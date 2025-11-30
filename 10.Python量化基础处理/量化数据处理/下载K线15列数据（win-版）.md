

```python
import ccxt

import ccxt.pro

import pandas as pd

import asyncio

import time

from pathlib import Path

from datetime import datetime, timedelta

import os

import warnings

import json

from pandas.errors import DtypeWarning

# 进度条（可选）

try:

    from tqdm import tqdm

except Exception:

    tqdm = None

  

# 屏蔽不影响运行的警告输出

warnings.filterwarnings("ignore", category=UserWarning, message=r".*infer_datetime_format.*")

warnings.filterwarnings("ignore", category=DtypeWarning)

  

# ================= 核心配置参数 =================

TIMEFRAME = "1h"  # K线周期：1小时

START_UPDATE_TIME = datetime(2025, 10, 20, 0, 0)  # 增量更新默认起始时间（仅在无历史文件时使用）

LIMIT_PER_REQUEST = 1000  # 单次API请求最大条数（币安1H周期支持最大1000条）

  

# 保存路径（绝对路径）

SPOT_SAVE_DIR = r"E:\000.Quantlab\Data\coin-binance-candle-csv-1h"  # 现货路径

SWAP_SAVE_DIR = r"E:\000.Quantlab\Data\coin-binance-swap-candle-csv-1h"  # U本位合约路径

  

# 字段配置（差异化）

SPOT_FIELDS = [

    "candle_begin_time", "open", "high", "low", "close", "volume",

    "quote_volume", "trade_num", "taker_buy_base_asset_volume",

    "taker_buy_quote_asset_volume", "Spread", "symbol",

    "avg_price_1m", "avg_price_5m"

]  # 现货14列（无fundingRate）

  

SWAP_FIELDS = [

    "candle_begin_time", "open", "high", "low", "close", "volume",

    "quote_volume", "trade_num", "taker_buy_base_asset_volume",

    "taker_buy_quote_asset_volume", "Spread", "symbol",

    "avg_price_1m", "avg_price_5m", "fundingRate"

]  # 合约15列（含fundingRate）

  

MAX_CONCURRENCY = 15  # 最大并发数（避免429限速）

# Spread 回填并发（本地CPU/IO并发，适度即可）

SPREAD_BACKFILL_CONCURRENCY = 16

# ===============================================

  

# 是否保留原始小数的字符串表示（不做四舍五入、不固定小数位）

PRESERVE_RAW_DECIMALS = True

def init_save_dir():

    """初始化现货/合约保存目录（确保路径存在）"""

    Path(SPOT_SAVE_DIR).mkdir(parents=True, exist_ok=True)

    Path(SWAP_SAVE_DIR).mkdir(parents=True, exist_ok=True)

    print(f"现货数据保存路径：{SPOT_SAVE_DIR}")

    print(f"U本位合约数据保存路径：{SWAP_SAVE_DIR}")

    return SPOT_SAVE_DIR, SWAP_SAVE_DIR

  

def get_existing_end_time(file_path):

    """获取已有CSV文件的最后一条K线时间（用于增量更新）"""

    if not os.path.exists(file_path):

        return START_UPDATE_TIME  # 文件不存在，从起始时间开始下载

    try:

        # 直接解析首列（A列）最后一条为时间，不依赖表头

        # 明确跳过第一行说明文本（A1），第二行作为列名（A2），数据从 A3 开始

        def read_last_time_from_first_col(path):

            encodings = ['utf-8-sig', 'utf-8', 'gb18030', 'gbk', 'latin1']

            for enc in encodings:

                # 首选：跳过第一行，将第二行作为表头，读取首列

                try:

                    df = pd.read_csv(

                        path,

                        encoding=enc,

                        skiprows=1,           # 跳过说明行（A1）

                        usecols=[0],          # 仅读取 A 列

                        on_bad_lines='skip',

                        low_memory=False

                    )

                    series = df.iloc[:, 0].dropna().astype(str).str.replace('\ufeff', '', regex=False).str.strip()

                    parsed = pd.to_datetime(series, errors='coerce').dropna()

                    if not parsed.empty:

                        return parsed.iloc[-1]

                except Exception:

                    pass

  

                # 备选：无表头读取，明确跳过前两行（A1 说明 + A2 列名）

                try:

                    df = pd.read_csv(

                        path,

                        encoding=enc,

                        header=None,

                        skiprows=[0, 1],      # 跳过说明与列名

                        usecols=[0],

                        on_bad_lines='skip',

                        low_memory=False

                    )

                    series = df.iloc[:, 0].dropna().astype(str).str.replace('\ufeff', '', regex=False).str.strip()

                    parsed = pd.to_datetime(series, errors='coerce').dropna()

                    if not parsed.empty:

                        return parsed.iloc[-1]

                except Exception:

                    continue

  

            # 尝试检测编码（如果 chardet 可用）

            try:

                import chardet

                with open(path, 'rb') as f:

                    raw = f.read(4096)

                enc = chardet.detect(raw).get('encoding')

                if enc:

                    df = pd.read_csv(

                        path,

                        encoding=enc,

                        skiprows=1,

                        usecols=[0],

                        on_bad_lines='skip',

                        low_memory=False

                    )

                    series = df.iloc[:, 0].dropna().astype(str).str.replace('\ufeff', '', regex=False).str.strip()

                    parsed = pd.to_datetime(series, errors='coerce').dropna()

                    if not parsed.empty:

                        return parsed.iloc[-1]

            except Exception:

                pass

            return None

  

        last_time = read_last_time_from_first_col(file_path)

        if last_time is None:

            return START_UPDATE_TIME

        # 下一条K线时间 = 最后一条时间 + 1小时（避免重复）

        next_start_time = last_time + timedelta(hours=1)

        return max(next_start_time, START_UPDATE_TIME)  # 确保不早于配置的起始时间

    except Exception as e:

        print(f"读取 {os.path.basename(file_path)} 失败，回退到起始时间")

        return START_UPDATE_TIME

  

async def fetch_klines(exchange, symbol, timeframe, start_time, end_time):

    """异步获取指定时间范围的K线数据（支持分页请求）"""

    all_klines = []

    current_start = start_time.timestamp() * 1000  # 转为毫秒级时间戳

    end_timestamp = end_time.timestamp() * 1000

    while current_start < end_timestamp:

        try:

            # 币安API参数：symbol（无/）、interval、startTime、endTime、limit

            params = {

                'symbol': symbol.replace('/', ''),

                'interval': timeframe,

                'startTime': int(current_start),

                'endTime': int(min(current_start + LIMIT_PER_REQUEST * 3600 * 1000, end_timestamp)),

                'limit': LIMIT_PER_REQUEST

            }

            # 根据市场类型调用对应API

            if exchange.options['defaultType'] == 'spot':

                klines = await exchange.publicGetKlines(params)

            else:  # swap（U本位合约）

                klines = await exchange.fapiPublicGetKlines(params)

            if not klines:

                break  # 无更多数据

            all_klines.extend(klines)

            # 更新下一页起始时间（最后一条K线的结束时间 + 1ms）

            # 注意：部分环境/库版本下返回的 close_time 可能为字符串，需要先转换为整数

            last_kline_end = int(klines[-1][6])  # 第7列是 close_time（毫秒）

            current_start = last_kline_end + 1

            # 避免请求过快（配合enableRateLimit）

            await asyncio.sleep(0.5)

        except Exception as e:

            msg = str(e)

            # 对不可用/下架交易对直接跳过，避免重复报错

            if (

                'Invalid symbol' in msg or

                'Invalid symbol status' in msg or

                'code":-1121' in msg or

                'code":-1122' in msg

            ):

                print(f"{symbol}：交易对不可用或已下架，跳过")

                return None

            print(f"获取 {symbol} K线失败（时间范围：{pd.to_datetime(current_start, unit='ms')}）：{e}")

            await asyncio.sleep(2)  # 失败后延迟重试

    # 转换为DataFrame并处理字段

    if not all_klines:

        return None

    # 原始12列字段（对应币安API返回）

    base_columns = [

        'candle_begin_time', 'open', 'high', 'low', 'close', 'volume',

        'close_time', 'quote_volume', 'trade_num',

        'taker_buy_base_asset_volume', 'taker_buy_quote_asset_volume', 'ignore'

    ]

    df = pd.DataFrame(all_klines, columns=base_columns)

    # 数据类型转换

    numeric_cols = ['open', 'high', 'low', 'close', 'volume', 'quote_volume',

                   'trade_num', 'taker_buy_base_asset_volume', 'taker_buy_quote_asset_volume']

    # 保留原始字符串：不转 float；若需要数值运算再在读入时转

    if not PRESERVE_RAW_DECIMALS:

        df[numeric_cols] = df[numeric_cols].astype(float)

    # 先显式转换为数值以兼容 pandas 未来行为，再转为 datetime

    df['candle_begin_time'] = pd.to_datetime(pd.to_numeric(df['candle_begin_time'], errors='coerce'), unit='ms')

    # 保留核心字段（去除close_time和ignore）

    df = df[['candle_begin_time'] + numeric_cols]

    return df

  

async def fetch_funding_rate(exchange, symbol, start_time, end_time):

    """获取U本位合约的资金费率（按时间范围匹配K线）"""

    try:

        params = {

            'symbol': symbol.replace('/', ''),

            'startTime': int(start_time.timestamp() * 1000),

            'endTime': int(end_time.timestamp() * 1000),

            'limit': 1000

        }

        funding_data = await exchange.fapiPublicGetFundingRate(params)

        if not funding_data:

            return None

        df = pd.DataFrame(funding_data)

        # 先显式转换为数值以兼容 pandas 未来行为，再转为 datetime

        df['fundingTime'] = pd.to_datetime(pd.to_numeric(df['fundingTime'], errors='coerce'), unit='ms')

        # 保留原始资金费率字符串（如 "0.00010000"），避免四舍五入或丢失尾随零

        if not PRESERVE_RAW_DECIMALS:

            df['fundingRate'] = df['fundingRate'].astype(float)

        # 资金费率每8小时一次，按K线时间"最近匹配"

        df.rename(columns={'fundingTime': 'candle_begin_time'}, inplace=True)

        return df[['candle_begin_time', 'fundingRate']]

    except Exception as e:

        print(f"获取 {symbol} 资金费率失败：{e}")

        return None

  

def _detect_existing_encoding(path: str) -> str:

    """检测已有文件的编码；若不可用则回退为 gbk。

    - 优先保持原编码，避免出现“混合编码”导致后续读取失败。

    """

    try:

        import chardet

        with open(path, 'rb') as f:

            head = f.read(4096)

        enc = chardet.detect(head).get('encoding')

        if not enc:

            return 'gbk'

        enc_lower = enc.lower()

        # 统一常见中文编码为 gbk（回测使用 gbk 读取）

        if 'gb' in enc_lower:

            return 'gbk'

        # 检测 BOM，选择 utf-8-sig

        if head.startswith(b'\xef\xbb\xbf'):

            return 'utf-8-sig'

        return 'utf-8'

    except Exception:

        return 'gbk'

  

def _append_csv(file_path: str, df: pd.DataFrame, header_fields: list):

    """以增量方式追加到 CSV（首写入包含表头）。保持与原文件编码一致；新文件使用 gbk。"""

    exists = os.path.exists(file_path)

    # 保证列顺序

    df = df[header_fields]

    enc = _detect_existing_encoding(file_path) if exists else 'gbk'

    if not exists:

        # 新文件：先写入一个空首行，再写表头 + 数据，保持历史格式（A1 空行，A2 表头）

        with open(file_path, 'w', encoding=enc) as f:

            f.write("\n")

        df.to_csv(file_path, mode='a', header=True, index=False, encoding=enc)

    else:

        # 旧文件：直接追加，不改动首行与表头结构

        df.to_csv(file_path, mode='a', header=False, index=False, encoding=enc)

  

def _write_csv_with_blank_first_line(file_path: str, df: pd.DataFrame, header_fields: list):

    """覆盖写入 CSV，强制保持第一行为空，第二行作为表头，用于回填重写。

    - 保持与原文件编码一致；若不存在则使用 gbk（兼容回测）。

    - 保证不会删除第一行（仅写入空行），以兼容历史文件格式。

    """

    # 保证列顺序

    df = df[header_fields]

    enc = _detect_existing_encoding(file_path) if os.path.exists(file_path) else 'gbk'

    # 先写空首行

    with open(file_path, 'w', encoding=enc) as f:

        f.write("\n")

    # 再写表头和数据

    df.to_csv(file_path, mode='a', header=True, index=False, encoding=enc)

  

async def process_spot_symbol(symbol, semaphore, exchange_spot, spot_dir):

    """处理单个现货交易对（独立保存）"""

    async with semaphore:

        symbol_clean = symbol.replace('/', '-')

        spot_file = os.path.join(spot_dir, f"{symbol_clean}.csv")

  

        spot_start = get_existing_end_time(spot_file)

        current_end = datetime.now().replace(minute=0, second=0, microsecond=0)

  

        if spot_start >= current_end:

            print(f"{symbol} - 现货：已与最新（{current_end}）对齐，跳过")

            return True

  

        try:

            print(f"{symbol} - 现货：从 {spot_start} 增量到 {current_end}")

            spot_df = await fetch_klines(exchange_spot, symbol, TIMEFRAME, spot_start, current_end)

            if spot_df is not None and not spot_df.empty:

                # 延后计算 Spread，先留空

                spot_df['Spread'] = pd.NA

                spot_df['symbol'] = symbol

                spot_df['avg_price_1m'] = spot_df['open']

                spot_df['avg_price_5m'] = spot_df['open']

  

                _append_csv(spot_file, spot_df, SPOT_FIELDS)

                print(f"{symbol} - 现货：成功新增 {len(spot_df)} 条")

            else:

                print(f"{symbol} - 现货：无新增数据（API未返回，可能该时段无成交/符号停用）")

            return True

        except Exception as e:

            print(f"{symbol} - 现货处理失败：{e}")

            return False

  

async def process_swap_symbol(symbol, semaphore, exchange_swap, exchange_spot, swap_dir):

    """处理单个U本位合约交易对（独立保存）"""

    async with semaphore:

        symbol_clean = symbol.replace('/', '-')

        swap_file = os.path.join(swap_dir, f"{symbol_clean}.csv")

  

        swap_start = get_existing_end_time(swap_file)

        current_end = datetime.now().replace(minute=0, second=0, microsecond=0)

  

        if swap_start >= current_end:

            print(f"{symbol} - 合约：已与最新（{current_end}）对齐，跳过")

            return True

  

        try:

            print(f"{symbol} - 合约：从 {swap_start} 增量到 {current_end}")

            swap_df = await fetch_klines(exchange_swap, symbol, TIMEFRAME, swap_start, current_end)

            if swap_df is not None and not swap_df.empty:

                # 延后计算 Spread，先留空

                swap_df['Spread'] = pd.NA

                swap_df['symbol'] = symbol

                swap_df['avg_price_1m'] = swap_df['open']

                swap_df['avg_price_5m'] = swap_df['open']

  

                # 资金费率并入（最近匹配）

                funding_df = await fetch_funding_rate(exchange_swap, symbol, swap_start, current_end)

                if funding_df is not None and not funding_df.empty:

                    swap_df = pd.merge_asof(

                        swap_df.sort_values('candle_begin_time'),

                        funding_df.sort_values('candle_begin_time'),

                        on='candle_begin_time',

                        direction='nearest'

                    )

                else:

                    swap_df['fundingRate'] = None

  

                _append_csv(swap_file, swap_df, SWAP_FIELDS)

                print(f"{symbol} - 合约：成功新增 {len(swap_df)} 条")

            else:

                print(f"{symbol} - 合约：无新增数据（API未返回，可能该时段无成交/符号停用）")

            return True

        except Exception as e:

            print(f"{symbol} - 合约处理失败：{e}")

            return False

  

def _state_file_path(swap_dir: str) -> str:

    return os.path.join(swap_dir, "_spread_backfill_state.json")

  

def _load_spread_state(swap_dir: str) -> dict:

    path = _state_file_path(swap_dir)

    if os.path.exists(path):

        try:

            with open(path, 'r', encoding='utf-8') as f:

                return json.load(f)

        except Exception:

            return {}

    return {}

  

def _save_spread_state(swap_dir: str, state: dict):

    path = _state_file_path(swap_dir)

    try:

        with open(path, 'w', encoding='utf-8') as f:

            json.dump(state, f, ensure_ascii=False, indent=2)

    except Exception as e:

        print(f"Spread 回填状态文件写入失败：{e}")

  

def _robust_read_csv(path: str, expect_fields: list) -> pd.DataFrame | None:

    """以多编码与多读法健壮读取CSV。

    - 优先尝试正常读取；若缺少列名或解码失败，回退跳过首行说明/无表头读取。

    - 支持现货(14列)与合约(15列)文件。

    """

    encodings = ['utf-8-sig', 'utf-8', 'gb18030', 'gbk', 'latin1']

    for enc in encodings:

        # 方式1：常规读取（有表头）

        try:

            df = pd.read_csv(path, encoding=enc, on_bad_lines='skip', low_memory=False)

            if 'candle_begin_time' in df.columns:

                return df

        except Exception:

            pass

  

        # 方式2：跳过首行说明（A1），第二行为表头

        try:

            df = pd.read_csv(path, encoding=enc, skiprows=1, on_bad_lines='skip', low_memory=False)

            if 'candle_begin_time' in df.columns:

                return df

        except Exception:

            pass

  

        # 方式3：无表头读取，跳过前两行（说明+列名），按预期列数赋名

        try:

            df = pd.read_csv(path, encoding=enc, header=None, skiprows=[0, 1], on_bad_lines='skip', low_memory=False)

            # 列数匹配时赋名

            if len(df.columns) == len(expect_fields):

                df.columns = expect_fields

                return df

        except Exception:

            pass

    return None

  

async def compute_and_backfill_spread(spot_dir: str, swap_dir: str):

    """增量回填 Spread：记录每个交易对最后回填时间，仅回填新增区间。

    Spread = 合约收盘价 / 现货收盘价 - 1。

    若某时间点单侧不存在，则该行 Spread 保持为空。

    状态记录存储在合约目录下：_spread_backfill_state.json

    """

    try:

        spot_files = {f for f in os.listdir(spot_dir) if f.endswith('.csv')}

        swap_files = {f for f in os.listdir(swap_dir) if f.endswith('.csv')}

        common_files = sorted(spot_files & swap_files)

        if not common_files:

            print("Spread 回填：无共同交易对文件，跳过")

            return

  

        print(f"第 5 步：开始异步回填 Spread，共 {len(common_files)} 个交易对……")

  

        state = _load_spread_state(swap_dir)

  

        def _process_one(fname: str, last_ms_val: int | None):

            spot_path = os.path.join(spot_dir, fname)

            swap_path = os.path.join(swap_dir, fname)

  

            spot_df = _robust_read_csv(spot_path, SPOT_FIELDS)

            swap_df = _robust_read_csv(swap_path, SWAP_FIELDS)

            if spot_df is None or swap_df is None:

                raise UnicodeDecodeError('codec', b'', 0, 1, 'decode failed')

  

            # 清洗列名以防止不一致

            spot_df.columns = [str(c).strip().replace('\ufeff', '') for c in spot_df.columns]

            swap_df.columns = [str(c).strip().replace('\ufeff', '') for c in swap_df.columns]

  

            # 标准化时间与数值

            spot_df['candle_begin_time'] = pd.to_datetime(spot_df['candle_begin_time'], errors='coerce')

            swap_df['candle_begin_time'] = pd.to_datetime(swap_df['candle_begin_time'], errors='coerce')

            spot_df['close'] = pd.to_numeric(spot_df['close'], errors='coerce')

            swap_df['close'] = pd.to_numeric(swap_df['close'], errors='coerce')

  

            # 仅保留有效时间与收盘价

            spot_df = spot_df.dropna(subset=['candle_begin_time', 'close'])

            swap_df = swap_df.dropna(subset=['candle_begin_time', 'close'])

  

            # 左连接到合约数据，以现货收盘价匹配同一时刻

            merged = pd.merge(

                swap_df[['candle_begin_time', 'close']].rename(columns={'close': 'swap_close'}),

                spot_df[['candle_begin_time', 'close']].rename(columns={'close': 'spot_close'}),

                on='candle_begin_time',

                how='left'

            )

            # 计算 Spread

            spread_series = merged.apply(

                lambda r: (r['swap_close'] / r['spot_close'] - 1) if pd.notnull(r['swap_close']) and pd.notnull(r['spot_close']) else pd.NA,

                axis=1

            )

  

            # 将计算结果写回原 swap_df 的 Spread 列

            swap_df['Spread'] = spread_series

  

            # 如果原文件没有fundingRate列，补齐为空（确保列序完整）

            if 'fundingRate' not in swap_df.columns:

                swap_df['fundingRate'] = pd.NA

  

            # 覆盖写回，保持第一行空、第二行为表头、原编码

            _write_csv_with_blank_first_line(swap_path, swap_df, SWAP_FIELDS)

  

            # 统计新增非空 Spread 的数量（用于日志）

            new_spread_count = int(spread_series.notna().sum())

            return new_spread_count

  

        # 并发执行（数量有限，避免I/O拥堵）

        from concurrent.futures import ThreadPoolExecutor, as_completed as as_completed_thread

        completed, up_to_date, failed = 0, 0, 0

        with ThreadPoolExecutor(max_workers=SPREAD_BACKFILL_CONCURRENCY) as pool:

            futures = {}

            for fname in common_files:

                last = state.get(fname)

                futures[pool.submit(_process_one, fname, last)] = fname

            for fut in as_completed_thread(futures):

                fname = futures[fut]

                try:

                    cnt = fut.result()

                    completed += 1

                    if cnt > 0:

                        print(f"{fname.replace('.csv','')} - Spread 回填完成（新增 {cnt} 条）")

                    else:

                        print(f"{fname.replace('.csv','')} - Spread 回填：无新增区间（已最新）")

                except Exception as e:

                    failed += 1

                    print(f"{fname.replace('.csv','')} - Spread 回填失败：{e}")

  

        print(f"Spread 回填汇总：完成 {completed}，已最新 {up_to_date}，失败 {failed}")

    except Exception as e:

        print(f"Spread 回填过程异常：{e}")

  

async def main():

    # 1. 初始化交易所（现货 + U本位合约）

    exchange_spot = ccxt.pro.binance({

        'enableRateLimit': True,

        'timeout': 20000,

        'aiohttp_proxy': 'http://127.0.0.1:10810',

        'options': {

            'defaultType': 'spot',

            'adjustForTimeDifference': True,

            # 显式禁用非现货类型，避免内部聚合请求到 dapi

            'types': {'spot': True, 'future': False, 'delivery': False}

        }

    })

    # 使用 binanceusdm（USDT 本位永续/合约），避免触发 dapi（币本位）端点

    exchange_swap = ccxt.pro.binanceusdm({

        'enableRateLimit': True,

        'timeout': 20000,

        'aiohttp_proxy': 'http://127.0.0.1:10810',

        'options': {'defaultType': 'future', 'adjustForTimeDifference': True}

    })

    # 2. 初始化保存目录

    spot_dir, swap_dir = init_save_dir()

    try:

        # 3. 分别筛选 USDT 计价的现货与 U 本位合约交易对（独立覆盖）

        print("正在加载市场并筛选 USDT 交易对（现货/合约分别覆盖）...")

        # 现货端点：直接使用 /api/v3/exchangeInfo，避免 ccxt 聚合请求触发 dapi

        for attempt in range(3):

            try:

                spot_info = await exchange_spot.publicGetExchangeInfo()

                break

            except Exception as e:

                if attempt == 2:

                    raise

                print(f"现货 exchangeInfo 加载失败，重试中：{e}")

                await asyncio.sleep(2)

  

        # 合约端仅使用 USDT-M（fapi），不会触发 dapi

        for attempt in range(3):

            try:

                await exchange_swap.load_markets()

                break

            except Exception as e:

                if attempt == 2:

                    raise

                print(f"合约市场信息加载失败，重试中：{e}")

                await asyncio.sleep(2)

  

        # 解析现货 USDT 交易对（状态为 TRADING 且允许现货交易）

        spot_syms_raw = []

        for s in spot_info.get('symbols', []):

            try:

                if (

                    s.get('quoteAsset') == 'USDT' and

                    s.get('status') == 'TRADING' and

                    s.get('isSpotTradingAllowed', False)

                ):

                    base = s.get('baseAsset')

                    if base:

                        spot_syms_raw.append(f"{base}/USDT")

            except Exception:

                continue

  

        # 解析合约 USDT 交易对（active 且为合约/永续）

        swap_markets = {sym: m for sym, m in exchange_swap.markets.items()

                         if m.get('quote') == 'USDT' and (m.get('swap') or m.get('contract')) and m.get('active', True)}

  

        normalize = lambda sym: sym.split(':')[0]

        spot_syms = sorted({normalize(s) for s in spot_syms_raw})

        swap_syms = sorted({normalize(s) for s in swap_markets.keys()})

  

        print(f"现货 USDT 交易对数量：{len(spot_syms)}")

        print("现货示例：", spot_syms[:10])

        print(f"合约 USDT 交易对数量：{len(swap_syms)}")

        print("合约示例：", swap_syms[:10])

  

        # 4. 并发处理（现货与合约独立队列）

        semaphore = asyncio.Semaphore(MAX_CONCURRENCY)

        spot_tasks = [process_spot_symbol(sym, semaphore, exchange_spot, spot_dir) for sym in spot_syms]

        swap_tasks = [process_swap_symbol(sym, semaphore, exchange_swap, exchange_spot, swap_dir) for sym in swap_syms]

  

        start_time = time.time()

        spot_results = await asyncio.gather(*spot_tasks)

        swap_results = await asyncio.gather(*swap_tasks)

        end_time = time.time()

  

        # 5. 回填 Spread（并发异步，仅对两侧均存在的交易对）

        await compute_and_backfill_spread(spot_dir, swap_dir)

  

        # 6. 统计结果

        spot_success = sum(1 for r in spot_results if r)

        swap_success = sum(1 for r in swap_results if r)

        spot_fail = len(spot_results) - spot_success

        swap_fail = len(swap_results) - swap_success

  

        print("\n===== 增量更新完成（独立下载） =====")

        print(f"总耗时：{end_time - start_time:.2f} 秒")

        print(f"现货成功：{spot_success}，失败：{spot_fail}")

        print(f"合约成功：{swap_success}，失败：{swap_fail}")

        print(f"现货数据路径：{spot_dir}")

        print(f"合约数据路径：{swap_dir}")

    finally:

        await exchange_spot.close()

        await exchange_swap.close()

  

if __name__ == "__main__":

    # 解决Windows系统asyncio事件循环问题

    if os.name == 'nt':

        asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())

    asyncio.run(main())
```