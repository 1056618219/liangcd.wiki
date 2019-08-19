ls: 列出目录  
cd：切换目录  
pwd：显示目前的目录  
mkdir：创建一个新的目录  
rmdir：删除一个空的目录   
cp: 复制文件或目录  
rm: 移除文件或目录  rm 1.txt
mv: 移动文件与目录，或修改文件与目录的名称  

cd (切换目录)  
cd是Change Directory的缩写，这是用来变换工作目录的命令。
```
#使用 mkdir 命令创建 runoob 目录
[root@www ~]# mkdir runoob

#使用绝对路径切换到 runoob 目录
[root@www ~]# cd /root/runoob/

#使用相对路径切换到 runoob 目录
[root@www ~]# cd ./runoob/

# 表示回到自己的家目录，亦即是 /root 这个目录
[root@www runoob]# cd ~

# 表示去到目前的上一级目录，亦即是 /root 的上一级目录的意思；
[root@www ~]# cd ..
```
more
一页一页翻动
```
[root@www ~]# more /etc/man_db.config 
#
# Generated automatically from man.conf.in by the
# configure script.
#
# man.conf from man-1.6d
....(中间省略)....
--More--(28%)  <== 重点在这一行喔！你的光标也会在这里等待你的命令
```
在 more 这个程序的运行过程中，你有几个按键可以按的：

空白键 (space)：代表向下翻一页；  
Enter         ：代表向下翻『一行』；  
/字串         ：代表在这个显示的内容当中，向下搜寻『字串』这个关键字；  
:f            ：立刻显示出档名以及目前显示的行数；  
q             ：代表立刻离开 more ，不再显示该文件内容。  
b 或 [ctrl]-b ：代表往回翻页，不过这动作只对文件有用，对管线无用。  


less  
一页一页翻动，以下实例输出/etc/man.config文件的内容：  
````
[root@www ~]# less /etc/man.config
#
# Generated automatically from man.conf.in by the
# configure script.
#
# man.conf from man-1.6d
....(中间省略)....
:   <== 这里可以等待你输入命令！
```
less运行时可以输入的命令有：

空白键    ：向下翻动一页；  
[pagedown]：向下翻动一页；  
[pageup]  ：向上翻动一页；  
/字串     ：向下搜寻『字串』的功能；  
?字串     ：向上搜寻『字串』的功能；  
n         ：重复前一个搜寻 (与 / 或 ? 有关！)  
N         ：反向的重复前一个搜寻 (与 / 或 ? 有关！)  
q         ：离开 less 这个程序；  

cat 直接输出文件全部内容  
vi  文件内容的修改  
vi 文件名   
（1）命令行模式，不能修改  
（2）按i 从命令行模式进入插入模式，才能修改文件，按esc退出插入模式，进入命令行模式  
（3）按shift+：进入底行模式，进行文件保存或不保存    
    wq文件保存  
    q！强制退出，不保存文件