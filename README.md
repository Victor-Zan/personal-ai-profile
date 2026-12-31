# 跨 AI 个人档案

以私有仓库 `Victor-Zan/ai-profile` 的 `main` 分支为准。换设备或 AI 时，重新授权并读取仓库就能取回已保存的内容。未写入仓库的对话不会自动迁移。

| 根目录文件 | 用途 |
| --- | --- |
| [profile.md](profile.md) | 个人档案。偏好和项目只在这里维护 |
| [AGENTS.md](AGENTS.md) | Agent 读取、更新、隐私和冲突处理规则 |
| [README.md](README.md) | 接入、同步和版本回退说明 |

## 换 AI

在支持 GitHub 的 AI 中连接自己的账号，选择仅授权 `ai-profile`。只需读取时授予只读权限。需要更新时使用支持写入的连接，核对仓库内容权限为 **Contents → Read and write**。凭据只在平台的安全授权界面配置。参见 [GitHub 应用安装说明](https://docs.github.com/en/apps/use-github-apps/installing-a-github-app-from-a-third-party)和[访问令牌管理](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)。

在新对话或项目指令中粘贴下面这段话。

> 请读取 GitHub 私有仓库 Victor-Zan/ai-profile 的 main 分支，先读 AGENTS.md，再读 profile.md。告诉我你读到的版本和我的称呼，只应用与当前任务相关的偏好。仅当我明确要求更新档案时才写入，经隐私检查后提交并回读验证。无法读写时说明限制。

日常可以说「把这条偏好记到档案的课程学习部分」或「撤销上次对展示讲稿偏好的修改」。只支持上传文件的 AI 可以读取你提供的脱敏版 Markdown，但需要通过有写权限的 Agent 或本地 Git 保存修改。

## 换设备

在新设备安装 Git，登录有权访问该私有仓库的 GitHub 账号。首次执行以下命令，然后让本地 Agent 打开克隆的目录。

```sh
git clone https://github.com/Victor-Zan/ai-profile.git
cd ai-profile
git log -1 --oneline
```

后续编辑前运行 `git status --short`，确认没有未处理的修改，再运行 `git pull --ff-only`。编辑后检查差异，只提交本次变更。

```sh
git diff -- profile.md
git add -- profile.md
git diff --cached
git commit -m "更新课程学习偏好"
git push origin main
```

如果推送被拒绝，先读取远端变化，核对冲突后再提交。不要强制推送。

## 回退某次更新

在干净的 `main` 分支同步最新版本，找出要撤销的普通提交。先用 `git show` 核对该提交涉及的所有文件。

```sh
git pull --ff-only
git log --oneline -- profile.md
git show <提交号>
git revert --no-edit <提交号>
git push origin main
```

把 `<提交号>` 换成实际版本号。撤销会新增一个提交。如遇冲突，可用 `git revert --abort` 取消本次撤销。若只想恢复一段文字，从旧版本复制该段并按普通更新提交。回退不会抹去历史中的敏感信息，切勿提交凭据。
