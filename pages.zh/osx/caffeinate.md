# caffeinate

> 防止 Mac 进入休眠模式。
> 更多信息：<https://keith.github.io/xcode-man-pages/caffeinate.8.html>。

- 防止显示器因空闲而休眠，持续 1 小时（3600 秒）：

`caffeinate -u -t {{3600}}`

- 使用交流电源时，在指定命令退出前阻止系统休眠：

`caffeinate -s {{命令}}`

- 阻止系统因空闲而休眠，直到按下 `<Ctrl c>`：

`caffeinate -i`
