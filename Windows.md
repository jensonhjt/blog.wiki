# 命令行工具总结

* 计算文件的哈希值

  **CertUtil -hashfile InFile [HashAlgorithm]**
    ```
    certutil -hashfile WiresharkPortable_2.6.1.paf.exe SHA256
    SHA256 哈希(文件 WiresharkPortable_2.6.1.paf.exe):
    b2 bc 49 0d d4 2a ae 08 05 43 72 8d 97 87 bf f6 50 99 6e 96 5f 6c ac 0d 70 0f a3 ac 79 bf 99 81
    CertUtil: -hashfile 命令成功完成。  
    ```
* 通过ip地址查询主机名

  **nbtstat /A \<IPaddress\>**
    ```
    nbtstat /A 10.0.0.99
    ```
* WMIC(Windows Management InstrumentationCommand Line)

  **创建各种进程**
    ```
    wmic process call create “[Process Name]”
    wmic process call create “taskmgr.exe”
    ```
  **终止进程**
    ```
    wmic process where name=”explorer.exe” call terminate
    ```
  **查询系统设置**
    ```
    wmic environment get Description, VariableValue
    ```
* 命令行7-Zip递归(Recursive)解压缩zip/tar/tar.gz/tar.bz2

  **解压.zip压缩文件**
   - *-x 带目录解压*
   + *-o"%%~na" 输出到当前目录zip名文件夹*
    ```
    @echo off
    FOR /R %%a IN (*.zip) DO (
        7z.exe x "%%a" -o"%%~na"
        DEL /F "%%a"
    )
    ```
  **解压.tar.gz压缩文件**
  - *-so 输出到标准输出*
  + *-si 从标准输入读取*
  - *-aoa 已存在文件默认覆盖*
  + *-ttar 标准输入识别为TAR文件*
  - *-o"%%~dpna" 输出到原始路径zip名文件夹*
    ```
    @echo off
    FOR /R %%a IN (*.tar.gz) DO (
        7z.exe x "%%a" -so | 7z.exe x -aoa -si -ttar -o"%%~dpna"
        DEL /F "%%a"
    )
    ```
  **解压.rpm文件**
    ```
    @echo off
    FOR /R %%a IN (*.rpm) DO (
    	7z.exe e "%%a" -otmp
    	7z.exe x tmp/* -o*
    	rd /s /q tmp
        DEL /F "%%a"
    )
    ```
  **参考链接**  
    https://www.dotnetperls.com/7-zip-examples
