*nix platform skills
================
### Show the environment variables of a running process in Linux
  * step 1
    ```
    ps faux | grep 'your_process'
    ```
  * step 2-a
    ```
    cat /proc/PID/environ | tr '\0' '\n'
    strings /proc/PID/environ
    ```
  * step 2-b
    ```
    ps e -ww -p PID
    ```

