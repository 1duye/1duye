<p align="center">
  <img src="./assets/banner.svg" alt="Hi, I'm 1duye" width="100%" />
</p>

平时喜欢写一些趁手的桌面效率工具，也经常折腾 Windows 系统维护和 PE 启动环境；空闲时会玩玩无人机，研究离线巡线和自主飞行控制。

## 从课表到考场

课表里明明已经排好了考试科目和时间，到了看板软件里还要再手动录一遍，一直挺麻烦的。为了让整个流程自动跑起来，我写了两个配合工作的插件：

<p align="center">
  <img src="./assets/flow.svg" alt="ClassIsland 到 ExamAware 2 自动化流程" width="100%" />
</p>

- **[ExamAware2 联系人](https://github.com/1duye/ClassIsland.ExamRecorderPlugin)** · `C#`<br>
  在 ClassIsland 里给科目打上「考试」标记后，插件会自动读取当天课表生成考试档案，并同步给 ExamAware 2。
- **[自动放映](https://github.com/1duye/examaware-auto-player)** · `TypeScript`<br>
  收到档案后，在开考前自动全屏置顶展示考试信息，考完自动退出。就算一天连考几场，也不用守在电脑前手动切换。

## 系统维护 · [NWTF 社区 PE](https://github.com/1duye/nwtf-pe-v4-preview)

临时修电脑或者重装系统时，手边不一定随时有 U 盘。这个项目提供了 Windows 本地安装器，可以直接把 PE 写进本机启动菜单，重启就能进入维护环境；仓库里也附带了 Android 端安装器。

[下载预览版](https://github.com/1duye/nwtf-pe-v4-preview/releases/latest) · [Windows 安装指南](https://github.com/1duye/nwtf-pe-v4-preview/blob/main/installer/README.md)

## 常用方向与技术栈

<p align="center">
  <img src="./assets/focus.svg" alt="常用方向与技术栈" width="100%" />
</p>
