common operations and commands
================
* **一个命令的输出作为领一个命令的输入**：
    ```
    io_ftds_status show -p $(ps -ef|grep processName|grep -v grep|awk '{print $2}')
    ```
* **搜索特定类型文件内容，输出到文本文件**：	
    ```
    find . -name '*.sh'|xargs grep -n 'passw' > searchResult_0.txt
    find . -name '*.sh' -exec grep -nH 'passw' {} \; > searchResult_1.txt
    ```