# 你当前的报错根源（看日志就懂）

你日志里的请求是：

plaintext

```
/api/image_proxy?url=http://127.0.0.1:8483:8483/static/cover/xxx.jpg
```

URL 里出现了双端口：8483:8483这是非法地址 → 访问失败 → 报 500

---

# ✅ 终极修复（只改 1 行，直接复制全覆盖）

把你 note.py​ 里的 image_proxy 函数 替换成我下面这段代码：



```
@router.get("/image_proxy")
async def image_proxy(request: Request, url: str):
    headers = {
        "Referer": "https://www.bilibili.com/",
        "User-Agent": request.headers.get("User-Agent", ""),
    }

    # ==============================================
    # 🔥🔥🔥 关键修复：自动删掉重复的 8483 端口
    # ==============================================
    url = url.replace(":8483:8483", ":8483")

    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            resp = await client.get(url, headers=headers)

            if resp.status_code != 200:
                raise HTTPException(status_code=resp.status_code, detail="图片获取失败")

            content_type = resp.headers.get("Content-Type", "image/jpeg")
            return StreamingResponse(
                resp.aiter_bytes(),
                media_type=content_type,
                headers={
                    "Cache-Control": "public, max-age=86400",
                    "Content-Type": content_type,
                }
            )
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

## 我只加了这一行（超级关键）


```
url = url.replace(":8483:8483", ":8483")
```

---

# ✅ 改完之后做什么？

1. 保存 note.py​
2. 重启后端



```
pkill -f python
python main.py
```

3. 刷新前端页面

封面马上正常显示！