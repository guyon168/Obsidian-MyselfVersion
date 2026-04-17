
BiliNote前端只加载浏览器本地数据,没有直接加载后端生成的数据,对于部署在服务器上的多用户是有用的,但对于自用的单用户就非常多余,所以需要改下前端,直接读取后端本地生成历史而非依赖于浏览器本地缓存.
相关函数 get_task_status.

思路:以下是可能相关的 note.ts


-------------------------------------

恭喜大功告成！看着满满当当且带图带标题的本地历史记录，成就感直接拉满！

关于你截图里的控制台报错，**完全不用管，可以安心关掉控制台了**：
* `Cannot redefine property: ethereum`：这是你浏览器装的 Web3/钱包插件（如 MetaMask）注入页面时自带的报错，跟 BiliNote 毫无关系。
* `The AudioContext was not allowed to start`：浏览器自动阻止网页自动播放音频的常规提示，无视即可。
* `Received 'true' for a non-boolean attribute 'ordered'`：这是 React 的一个小警告，提示 Markdown 渲染库给 HTML 标签传了个不规范的属性，完全不影响功能和渲染。

下面我为你整理了**代码修改的终极总结文档**，以及**数据外置迁移指南**，方便你备份、记录和上传 GitHub。

---

### 📝 BiliNote 纯本地化历史记录改造总结 (备份专用)

**目标**：彻底废弃前端对浏览器 LocalStorage 的依赖，改为页面加载时直接从后端物理目录读取并渲染所有已生成的笔记历史，实现多端/清缓存不丢失。

#### 1. 后端修改：新增历史 ID 查询接口
**文件：** `backend/app/routers/note.py`
在原有 `get_task_status` 接口附近，添加以下代码，用于扫描后端数据目录中的所有结果文件：
```python
import os
# 请确保头部引入了 NOTE_OUTPUT_DIR（原项目通常在 config 或同文件顶部定义）

@router.get("/all_history_ids")
def get_all_history_ids():
    """读取后端本地生成的所有笔记任务 ID"""
    if not os.path.exists(NOTE_OUTPUT_DIR):
        return R.success([])
        
    task_ids = []
    for filename in os.listdir(NOTE_OUTPUT_DIR):
        # 只要最终的笔记结果文件，过滤掉中间过程文件
        if filename.endswith(".json") and not filename.endswith(".status.json"):
            task_id = filename.replace(".json", "")
            task_ids.append(task_id)
            
    # 按文件修改时间倒序（最新的在前）
    try:
        task_ids.sort(key=lambda x: os.path.getmtime(os.path.join(NOTE_OUTPUT_DIR, f"{x}.json")), reverse=True)
    except Exception:
        pass 
    
    return R.success(task_ids)
```

#### 2. 前端修改一：增加 API 请求
**文件：** `BillNote_frontend/src/services/note.ts`
在文件底部增加请求接口：
```typescript
// 获取后端本地所有的历史任务ID
export const getAllHistoryIds = async () => {
  try {
    return await request.get('/all_history_ids')
  } catch (e) {
    console.error('❌ 获取历史ID失败', e)
    throw e
  }
}
```

#### 3. 前端修改二：劫持并重写历史状态
**文件：** `BillNote_frontend/src/pages/HomePage/Home.tsx`
在 `HomePage` 组件中，引入 `getAllHistoryIds` 和 `get_task_status`。用以下 `useEffect` 替换原有的加载逻辑：
```tsx
  useEffect(() => {
    // 1. 拦截浏览器的 localStorage.setItem，防止 Zustand 把几MB的笔记塞进缓存导致 QuotaExceededError 崩溃
    const originalSetItem = window.localStorage.setItem;
    window.localStorage.setItem = function(key, value) {
      if (key === 'task-storage') return; // 直接丢弃
      originalSetItem.apply(this, [key, value]);
    };

    const fetchBackendHistory = async () => {
      try {
        useTaskStore.setState({ tasks: [] }); // 先清空前端旧缓存

        // 2. 获取 ID 列表并过滤掉过程文件 (如 _transcript, _audio)
        const res: any = await getAllHistoryIds();
        let rawIds = Array.isArray(res) ? res : (res?.data?.data || res?.data || []);
        const taskIds = rawIds.filter((id: string) => !id.includes('_'));
        if (taskIds.length === 0) return;

        // 3. 并发获取详情
        const historyResults = await Promise.all(taskIds.map((id: string) => get_task_status(id)));

        // 4. 数据清洗与完美映射 (解决下划线、端口号、字段丢失等 Bug)
        const validTasks = historyResults
          .map((r: any) => r?.data?.data || r?.data || r) 
          .filter(item => item && item.status === 'SUCCESS')
          .map(item => {
             const resultData = item.result || {};
             const realAudioMeta = item.audio_meta || resultData.audio_meta || {};
             
             // 提取 Markdown 并处理成字符串
             const mdText = Array.isArray(resultData.markdown) ? resultData.markdown.join('\n') : (resultData.markdown || '');

             // 魔法提取正文标题作为最后防线
             let extractedTitle = null;
             const titleMatch = mdText.match(/^#\s+(.+)$/m);
             if (titleMatch && titleMatch[1]) extractedTitle = titleMatch[1].trim();

             // 组装标题与封面图 (修复双端口bug)
             const finalTitle = realAudioMeta.title || realAudioMeta.video_id || resultData.video_id || extractedTitle || `本地笔记_${item.task_id.substring(0,6)}`;
             let finalCover = realAudioMeta.cover_url || item.cover_url || resultData.cover_url || '';
             if (finalCover) finalCover = finalCover.replace(':8483:8483', ':8483');

             return {
               ...resultData, 
               id: item.task_id,
               status: item.status,
               platform: item.platform || resultData.platform || 'local',
               markdown: mdText,
               
               // 驼峰命名适配 NoteHistory.tsx
               audioMeta: { title: finalTitle, cover_url: finalCover },
               
               // 防御 MarkdownViewer 白屏
               formData: item.formData || resultData.formData || { model_name: 'qwen3.6-plus' },
               config: item.config || resultData.config || { model_name: 'qwen3.6-plus' },
             };
          });

        // 5. 写入全局状态
        useTaskStore.setState({ tasks: validTasks });
      } catch (error) {
        console.error('加载后端本地历史失败:', error);
      }
    };

    fetchBackendHistory();

    return () => { window.localStorage.setItem = originalSetItem; }; // 卸载时恢复拦截器
  }, []);
```

---

### 🗂️ 数据存储目录外置迁移指南 (代码与数据分离)

你希望把 `data`、`note_results`、`static` 等数据目录移到项目外部的 `/Volumes/MacExt/UserFiles/Projects/BiliNoteData` 目录。这个思路非常专业，是标准的生产环境部署规范。

你只需要做两件事：

#### 第 1 步：物理移动文件夹
将当前项目 `backend` 目录下的 `data`、`static`（如果里面有 uploads 或 screenshots）、以及相关数据文件夹，全部**剪切/复制**到你的新目录 `/Volumes/MacExt/UserFiles/Projects/BiliNoteData` 下面。

#### 第 2 步：修改后端的 `.env` 配置为绝对路径
打开后端的 `.env` 文件，将相关目录的路径**从相对路径（`./`）改成外置目录的绝对路径**：

```env
# 通用
ENV=production
API_BASE_URL=http://127.0.0.1:8483

# ================= 数据分离配置 =================
# 将原来的 ./static/screenshots 改为绝对路径
OUT_DIR=/Volumes/MacExt/UserFiles/Projects/BiliNoteData/static/screenshots

# 将原来的 data 改为绝对路径
DATA_DIR=/Volumes/MacExt/UserFiles/Projects/BiliNoteData/data
# ===============================================

SCREENSHOT_BASE_URL=http://127.0.0.1:8483/static/screenshots
STATIC=/static
IMAGE_BASE_URL=/static/screenshots
# ... 下方保留原来的配置不变 ...
```

**⚠️ 注意事项（非常关键）：**
Python 代码中，通常会通过读取 `.env` 里的 `DATA_DIR` 来衍生出其他的子目录（例如项目代码里可能写了 `NOTE_OUTPUT_DIR = os.path.join(DATA_DIR, 'note_results')`）。
只要你把 `.env` 里的基础路径改成了绝对路径，程序下次运行生成笔记时，就会自动沿着这个绝对路径把文件写进你的 `BiliNoteData` 文件夹里。

**操作完成后：**
重启你的后端服务 (`python main.py`)。随便生成一篇新笔记，然后去外置的 `BiliNoteData` 目录里看一眼，如果新文件出现在那里，迁移就大功告成了！以后 Git 提交或删代码，再也不用担心误删自己辛苦生成的笔记了。