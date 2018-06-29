common operations and commands
================
* **本地库硬复位**（慎用：本地库中未远端merge提交的会遗失）：
    ```
    git fetch --all
    git reset --hard origin/branch_name
    git pull
    ```
* **本地库软复位**（回退最后一次commit，本地库中变更会保留）：
    ```
    git fetch --all
    git reset --soft origin/master
    git pull
    ```
* **查看添加远端仓库**：
    ```
    git remote -v
    git remote add [alias] [url]    //"url for http/ssh protocol"
    ```
* **使文件、文件夹脱离git管理**：
    ```
    git rm --cached [file_name]
    git rm -r --cached [directory_name]
    ```
* **删除具备权限仓库的远端分支**：
    ```
    git push origin --delete [the_remote_branch]
    说明：<origin> is remote named for the repository
    ```
