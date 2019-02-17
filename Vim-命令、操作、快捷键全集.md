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
