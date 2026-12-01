# 圣诞树离线固定版

基于 [jinlin1010/particle-christmas-tree](https://github.com/jinlin1010/particle-christmas-tree)，锁定提交 [b982203e2ffdbbdefca8b1903cdaa00e224638ed](https://github.com/jinlin1010/particle-christmas-tree/commit/b982203e2ffdbbdefca8b1903cdaa00e224638ed)。

## 使用

下载这个目录或整个仓库并解压，用 Edge、Chrome 或 Safari 打开本目录的 index.html。电脑可双击打开；手机需将文件交给浏览器打开，部分文件管理器内的预览不执行脚本。打开前即可断网，无需安装依赖或启动服务。

保留四种主题、星星/爱心树顶、烟花、星云聚散、照片墙、内置合成音乐。播放音乐需先点击 Music。

## 照片与隐私

- 点击 Style → Add Photos，或照片弹窗中的 Add Your Photos，在本机选择图片。
- 照片仅通过浏览器 blob 地址读取，不上传，不写入 GitHub，不保存在页面源码中；刷新后需要重新添加。
- 此版本用 CSP 禁止网络连接与外部脚本，删除摄像头、在线手势模型和分享链接功能。
- 断网状态下仍可添加照片并播放合成音乐。没有手势识别，可用触摸、鼠标和按钮。
- 本目录不包含用户照片。即使 GitHub 仓库公开，也只公开本目录内的代码与文档；不要手动提交私人照片。
- Clear 可移除本次照片。页面在关闭时释放本机照片 blob 地址。

## 来源与版本

原作署名与 MIT 许可保留在 LICENSE。upstream/index.html.txt 是固定提交的原始 HTML 文本存档，upstream/README.md 是对应的原始说明。可运行离线入口是本目录 index.html；原始存档的手势部分需要联网，不是本离线入口。

VERSION.json 记录原始提交和文件 SHA-256。校验方法：在本目录运行 PowerShell 命令 Get-FileHash -Algorithm SHA256 .\\index.html，并与 VERSION.json 中 offline_index_sha256 比较。

本版本没有自动更新、遥测或照片服务。仓库内未设置 GitHub Pages，也无需发布网站。

## 本机视频导出

点击工具栏「导出视频」开始录制，再次点击即可提前结束。默认录制 15 秒，可在 Style 面板选择 15/30/60 秒及是否包含音乐。视频包含圣诞树、烟花、照片墙和祝福文字，不包含操作按钮；查看照片弹窗时也会录入照片。

输出随当前窗口方向，最长边最多 1280 像素，目标 30 帧/秒，实际流畅度取决于设备。优先使用浏览器支持的 MP4，否则保存 WebM，不会把 WebM 改名成 MP4。录制完成自动下载，也可在 Style 中再次保存。录制和下载均在本机进行，不上传照片或视频。

录制期间保持页面在前台并避免旋转屏幕或调整窗口；切到后台或改变尺寸会提前结束并保存已录部分。手机浏览器是否支持录制需实际设备验证；若提示不支持，请在电脑 Chrome/Edge 使用。录制是实时进行的，15 秒视频需要约 15 秒。
