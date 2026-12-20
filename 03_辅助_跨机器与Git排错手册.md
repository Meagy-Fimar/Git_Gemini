# 跨机器协作与 Git 排错手册（辅助参考）

## 跨机器协作铁律
- **严禁放云盘同步区**：不要把 Git 仓库放在 OneDrive、iCloud、百度网盘等实时同步目录中，多机同步或断点续传极易写坏 `.git` 对象库。
  - 若历史项目已放在同步区，开工前先在终端执行 `git fsck --no-progress`；一旦报错立即停手，不要 `git init` 或强推覆盖。
- **分支纪律**：不要在两台电脑上同时修改同一个未推送的分支；坚持「开工先拉、收工必推」，把冲突留在本地解决。
- **凭据安全**：仅通过 Git Credential Manager 或 SSH Key 授权，严禁把 Personal Access Token 或密码写入代码、配置文件或 AI 对话框。

## 常见报错速查

### 1. Windows 推送报错 `schannel: SEC_E_NO_CREDENTIALS`
在当前项目的 VS Code 终端执行以下命令后重试 `git push`：
```bash
git config http.sslBackend openssl
```

### 2. 执行 `git pull --rebase` 提示有未提交改动（cannot pull with rebase: You have unstaged changes）
说明本地工作区有还没保存的修改，按以下顺序安全处理：
```bash
# 1. 把本地未提交的改动临时收进储藏区
git stash push -m "temp before pull"
# 2. 拉取 GitHub 最新代码
git pull --rebase
# 3. 把刚才储藏的本地改动恢复回来
git stash pop
```
> 若恢复时提示冲突（CONFLICT），打开 VS Code 左侧「源代码管理」查看标红文件，手动选择保留哪边代码后再 commit。

### 3. 推送被拒绝（`[rejected] main -> main (fetch first)`）
说明另一台电脑或 GitHub 网页端有比你本地更新的提交，**不要强推**，先拉取整合再推送：
```bash
git pull --rebase
git push
```