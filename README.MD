VS Code 与 GitHub 协作使用手册
本手册将引导你从零开始，使用 VS Code 与 GitHub 进行版本控制和协作开发。

前置准备
安装 Git
从 git-scm.com 下载并安装 Git。安装后，在终端运行 git --version 确认安装成功。

安装 VS Code
从 code.visualstudio.com 下载并安装 VS Code。

注册 GitHub 账号
访问 github.com 注册账号。

配置 Git 用户信息（首次使用需设置）
在终端中执行：

bash
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
1. 从 GitHub 克隆仓库到本地
方法一：使用 VS Code 命令面板
打开 VS Code，按 Ctrl+Shift+P 打开命令面板。

输入 Git: Clone，选择该命令。

输入 GitHub 仓库的 URL（如 https://github.com/用户名/仓库名.git），选择本地存放路径，完成后点击“打开”即可。

方法二：通过源代码管理视图
点击左侧活动栏的“源代码管理”图标（Ctrl+Shift+G）。

点击“克隆存储库”，输入 URL，选择路径。

方法三：终端命令
bash
git clone https://github.com/用户名/仓库名.git
cd 仓库名
code .    # 用 VS Code 打开当前目录
2. 本地编辑与提交
2.1 暂存更改（Stage）
在 VS Code 中修改文件后，打开“源代码管理”视图（Ctrl+Shift+G）。

修改过的文件会显示在“更改”列表中。

点击文件旁边的 + 按钮，将其添加到“暂存的更改”区域。
点击“更改”标题旁的 + 可一次性暂存所有更改。

2.2 提交（Commit）
在“源代码管理”视图顶部的输入框中，写一条简洁的提交信息。

按 Ctrl+Enter 或点击输入框上方的 ✔️ 按钮完成提交。

3. 推送与拉取（Push & Pull）
3.1 推送本地提交到 GitHub
提交后，点击“源代码管理”视图右上角的 ...（更多操作），选择“推送”。

如果是首次推送，可能需设置上游分支，按提示确认即可。
也可直接点击视图下方的蓝色“推送”按钮。

3.2 拉取远程更新
点击 ... → “拉取”（Pull），将 GitHub 上的最新代码合并到本地。

3.3 同步（Sync）
点击 ... → “同步”，相当于先拉取再推送，适用于单人协作或确保本地与远程一致。

4. 分支管理
4.1 创建分支
点击 VS Code 左下角的分支名（如 main），在弹出菜单中选择“创建新分支”。

输入分支名（如 feature-xyz），按回车。

4.2 切换分支
点击左下角分支名，从列表中选择要切换的分支。

4.3 合并分支
切换到目标分支（如 main）。

在命令面板中执行 Git: Merge，选择要合并的分支（如 feature-xyz）。

4.4 推送分支到 GitHub
在分支上提交后，点击 ... → “推送”，即可将新分支推送到远程。

5. 解决冲突
当拉取或合并时出现冲突，VS Code 会高亮显示冲突文件。

打开冲突文件，你会看到 <<<<<<< HEAD、=======、>>>>>>> 标记的冲突区域。

手动编辑，保留你需要的代码，删除冲突标记。

保存文件，暂存该文件，然后提交。

6. 使用 GitHub 扩展增强体验
推荐安装 GitHub Pull Requests and Issues 扩展：

在扩展商店搜索并安装。

登录 GitHub 后，可直接在 VS Code 中查看、创建和管理 PR 与 Issues。

7. 常用 Git 命令速查
操作	命令
克隆仓库	git clone <url>
查看状态	git status
暂存所有更改	git add .
提交	git commit -m "message"
推送	git push
拉取	git pull
创建分支	git branch <branch-name>
切换分支	git checkout <branch-name>
合并分支	git merge <branch-name>