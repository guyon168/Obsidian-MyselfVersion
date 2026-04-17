

## 功能名
### 模板
```
用途：  
平台：Mac  
命令/脚本：
版本记录:
- YYYY-MM-DD 初次编写
```


## 查看端口占用

用途：查看某个端口被谁占用
平台：Mac命令：

```
lsof -i tcp:8080
```

## 强制结束进程

用途：卡死程序强制关闭
平台：Mac命令

```
kill -9 PID
```

## 批量重命名文件

用途：批量给文件加前缀
平台：Mac脚本：

```
for file in *.png; do mv "$file" "prefix_$file"; done
```

plaintext

```

---
```
