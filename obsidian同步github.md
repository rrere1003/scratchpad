### 第一阶段：云端准备（建库与配钥匙）

1. **新建仓库**：在 GitHub 创建一个 Private（私有）仓库，拿到 HTTPS 地址。
    
2. **生成专属 Token**：
    
    - 路径：GitHub -> Settings -> Developer settings -> Personal access tokens -> **Fine-grained tokens**。
        
    - 配置：时间选最长（一年），Repository access 选 **Only select repositories**（选中刚建的笔记仓库）。
        
    - 权限：**Repository permissions -> Contents -> Read and write**（其余全保持空/默认）。
        
    - **保存 Token**：生成后立即复制那串 `github_pat_` 开头的代码，妥善保存。

---
### 第二阶段：本地环境与“纯净”过滤

1. **安装 Git 引擎**：确保电脑已安装 Git（去官网下载，一路 Next 默认安装即可）。
    
2. **配置 `.gitignore` 拦截器**（关键！只上传 md 文件）：
    
    - 在你的 Obsidian 笔记最外层文件夹，新建一个名为 `.gitignore` 的文本文件。
        
    - 填入以下 4 行代码并保存，它会把除 `.md` 之外的所有插件配置、图片等杂物挡在门外：
```Plaintext
/*
!/**/
!**/*.md
!.gitignore
```

---
### 第三阶段：底层桥梁搭建

最稳妥的方式是用底层的 CMD 终端完成第一次连接和推送。

1. 打开 Obsidian 笔记文件夹，点击上方**地址栏**，输入 `cmd` 按回车。
    
2. 在弹出的黑窗口中，依次按顺序敲入以下 5 行命令（每行敲完按回车）：
    
    - `git init` （初始化本地仓库）
        
    - `git remote add origin https://github.com/你的名字/你的仓库名.git` （连接云端）
        
    - `git add .` （打包当前的所有 md 文件）
        
    - `git commit -m "init"` （给这次打包贴个标签）
        
    - `git push -u origin master` （发射到云端！如果报错找不到 master，换成 `main` 再推一次）
        
3. **关键验证**：此时通常会弹窗要求输入账号密码。用户名填 GitHub 昵称，**密码填入刚才保存的 `github_pat_` 开头的 Token**。
    
4. 看到 `Writing objects: 100%` 等字样，说明首推成功。关闭黑窗口，以后再也不用打开它了。
---
### 第四阶段：Obsidian 插件配置（全自动驾驶）

回到 Obsidian，打开设置 -> 第三方插件 -> **Git** 选项页，进行最后调优。

**1. 自动化核心设置 (Automatic)：**

- **`Auto commit-and-sync interval`**：填入 `30` 或 `60`（每半小时/一小时自动备份）。
    
- **`Auto commit-and-sync after stopping file edits`**：**打开**（等你停下敲键盘再默默备份，防止卡顿）。
    
- **`Auto commit-and-sync after latest commit`**：**打开**（避免手动备份和自动备份时间撞车）。

**2. 免打扰设置 (Miscellaneous)：**

- **`Disable informative notifications`**：**打开**（后台成功同步时不弹窗烦你）。
    
- **`Disable error notifications`**：**保持关闭**（报错时必须弹窗通知，防患于未然）。
    
- **`Hide notifications for no changes`**：**打开**（笔记没改动时不弹窗）。