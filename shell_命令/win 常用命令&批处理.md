#### 1. Vim 编辑器命令

|模式|命令|功能说明|备注 / 错误修正|
|---|---|---|---|
|命令行模式|​yy​|快速复制当前行|-|
|命令行模式|​p​|在光标下一行粘贴|-|
|命令行模式|​u​|撤销上一步操作|-|
|命令行模式|​ctrl + r​|反撤销（恢复撤销操作）|原写法ctr+r​修正为ctrl + r​|
|命令行模式|​dd​|删除当前行|-|
|命令行模式|​Shift + zz​|保存并退出|原写法shift +zz​格式优化|
|命令行模式|​gg​/Shift + gg​|​gg​跳第一行，Shift+gg​跳最后一行|补充完整用法|
|末行模式|​:wq​|保存并退出|需先按:​进入末行模式|
|末行模式|​:q!​|强制不保存退出|需先按:​进入末行模式|

#### 2. 系统基础操作


```
# Linux与Windows切换（虚拟机/远程桌面类）
ctrl + alt  # 无语法错误，功能：系统界面切换
```

# 文件操作
### 重命名文件
```
mv 原文件名 新文件名  
```

### # 向a.txt追加内容
```
echo 'word' >> a.txt 
```
 
### 覆盖a.txt内容
```
echo 'word' > a.txt 
```
  

# 命令历史
### 查看所有执行过的命令
```
history  
```


# 软链接创建
```
ln -s 源文件/目录 目标软链接名  
```
Mac 已封装,通用软链接创建脚本快捷方式,在任意终端中输入
```
link
```

# 解压命令
### 解压.tar文件
```
tar -xvf file.tar 
```
     
### 解压.tar.gz文件
```
tar -zxvf file.tar.gz 
```


## 文件权限管理

### 权限说明：
```
-rwxr-r-- 
```

第一位：文件类型（-=普通文件，d=目录）；后9位分3组：属主/属组/其他用户（r=读，w=写，x=执行）

### 修改权限
（777=最高权限，-R递归修改目录及子文件）
```
chmod 777 a.txt        # 修改单个文件权限
```
```
chmod -R 777 目标目录  # 递归修改目录权限

```

#### 4. 文件 / 进程 / 端口查找


```
# 文件查找：全系统找a.txt
find / -name a.txt

# 文本过滤（grep）
grep 'error' test.log  # 查找test.log中包含error的行
cat a.txt | grep 'a'   # 过滤a.txt中包含a的行（补充引号，规范写法）

# 端口/进程相关
netstat -nlp | grep 22  # 查找22端口占用的进程
kill -9 进程PID         # 强制杀死进程（原写法kill -9 name错误，需用PID而非进程名）
```

#### 5. Sed 文本处理


```
# 替换行：替换/etc/passwd第2-5行为指定内容
nl /etc/passwd | sed '2,5c No 2-5 number'

# 全局替换：将testfile中所有is替换为are
sed 's/is/are/g' testfile

# 删除行：删除testfile中包含pig的行（原写法\%pig%d修正为规范格式）
sed '/pig/d' testfile

# 常用参数（补充完整）
sed -e '指令1' -e '指令2' 文件  # 执行多个编辑指令
sed -i 's/旧/新/g' 文件         # 直接修改文件内容（原地替换）
```

#### 6. Shell 脚本语法（修正格式 + 规范写法）

##### （1）数组


```
#!/bin/bash
# 数组定义
my_array=(A B "C" D)
array_name[0]=value0
array_name[1]=value1
array_name[2]=value2
```

##### （2）条件判断

```
#!/bin/bash
a=10
b=20
if [ $a == $b ]; then
   echo "a 等于 b"
elif [ $a -gt $b ]; then
   echo "a 大于 b"
elif [ $a -lt $b ]; then
   echo "a 小于 b"
else
   echo "没有符合的条件"
fi
```

##### （3）for 循环


```
#!/bin/bash
for loop in 1 2 3 4 5; do
    echo "The value is: $loop"
done
```

##### （4）while 循环


```
#!/bin/bash
int=1
while (( $int <= 5 )); do
    echo $int
    let "int++"
done
```

##### （5）case 分支


```
#!/bin/bash
echo '输入 1 到 4 之间的数字:'
echo '你输入的数字为:'
read aNum
case $aNum in
    1)  echo '你选择了 1' ;;
    2)  echo '你选择了 2' ;;
    3)  echo '你选择了 3' ;;
    4)  echo '你选择了 4' ;;
    *)  echo '你没有输入 1 到 4 之间的数字' ;;
esac
```

##### （6）函数


```
#!/bin/bash
# 定义函数
demoFun() {
    echo "这是我的第一个 shell 函数!"
}
echo "-----函数开始执行-----"
demoFun
echo "-----函数执行完毕-----"
```