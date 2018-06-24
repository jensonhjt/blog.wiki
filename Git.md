common operations and commands
================
* **本地库硬复位**（慎用：本地库中未远端merge提交的会遗失）：
    ```
    git fetch --all
    git reset --hard origin/branch_name
    git pull
    ```