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
