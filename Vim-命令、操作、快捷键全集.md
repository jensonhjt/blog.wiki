# [The ultimate Vim configuration: vimrc](https://github.com/amix/vimrc)

![VIM](https://dnp4pehkvoo6n.cloudfront.net/43c5af597bd5c1a64eb1829f011c208f/as/Ultimate%20Vimrc.svg)

版权声明：节选自 刘遄老师@微博 
================================================
* **在vim窗口中打开一个新文件**：
    ```
    :open file_name
    ```
* **切换到下一个/上一个文件**：
    ```
    :bn
    :bp
    ```
* **查看当前打开的文件列表，当前正在编辑的文件会用[]括起来**：
    ```
    :args
    ```
* **在当前行首插入/在当前行尾插入**：
    ```
    I
    A
    ```
* **在当前行之后/之前插入一行**：
    ```
    o
    O
    ```
* **查找命令**：
    ```
    /text　             向前查找text，按n查找下一个，按N健查找前一个
    ?text　             向后反向查找text，按n查找下一个，按N健查找前一个
    :set ignorecase     忽略大小写的查找
    :set noignorecase   不忽略大小写的查找
    *                   查找光标所在的单词
    #                   反向查找光标所在的单词
    :set hlsearch       高亮搜索结果
    :set nohlsearch     关闭高亮搜索显示
    :nohlsearch         关闭当前的高亮显示
    :set incsearch      增量搜索模式
    :set wrapscan       重新搜索
    ```
* **撤销和重做**：
    ```    
    u           撤销(Undo)
    U           撤销对整行的操作
    Ctrl + r    重做(Redo)即撤销的撤销
    ```
* **查找并替换**：
    ```    
    ra              将当前光标所在字符替换为a
    s/old/new       用new替换old，替换当前行的第一个匹配
    s/old/new/g     用new替换old，替换当前行的所有匹配
    %s/old/new      用new替换old，替换所有行的第一个匹配
    %s/old/new/g    用new替换old，替换整个文件的所有匹配
    :10,20 s/^/ /g  在第10行知第20行每行前面加一个空格，用于缩进
    ddp             交换光标所在行和其下紧邻的一行
    ```
* **删除命令**：
    ```
    3x      删除当前光标开始向后三个字符
    X       删除当前字符的前一个字符(X=dh)
    dl      删除当前字符(dl=x)
    dd      删除当前行
    dj      删除当前行和下一行
    dk      删除当前行和上一行
    10dd    删除当前行开始的10行
    D       删除当前字符至行尾(D=d$)
    kdgg    删除当前行之前所有行（不包括当前行）
    jdG     删除当前行之后所有行（不包括当前行）
    :2,10d  删除2-10行
    :1,$d   删除所有行
    J       合并两行：合并当前行和下一行
    ```
