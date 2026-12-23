# BaiduPCS-X2 二次开发说明

本仓库是 [qjfoidnh/BaiduPCS-Go](https://github.com/qjfoidnh/BaiduPCS-Go) 的 fork，二次开发为 Windows 本地桌面 GUI 壳 **BaiduPCS-X2 v4.4.3-gui**。

## 本次同步状态

- 自研 GUI 层：`internal/pcsgui/`；对上游的小幅改动集中在 `main.go`、`internal/pcsconfig/`。
- 受当前 GitHub 连接器限制（仅支持内联文本写入），本次仅同步了部分后端 Go 文本文件；图标 `.ico`、资源 `.syso`、提示图 `.png` 以及内嵌前端（`app.js` / `app.css` / `index.html`）尚未上传到本仓库。
- 完整源码快照（含全部二进制资源与内嵌前端）以本地交付源码包为准；配置 Git 凭据后通过 `git push` 全量同步。

## 构建

Go 1.23+，`CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-s -w" -o dist/BaiduPCS-X2.exe .`，详见 `build.bat` / `build-gui.sh`（待全量同步）。
