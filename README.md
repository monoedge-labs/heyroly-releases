<div align="center">

# HeyRoly

**在 Mac 和 iPhone 上跟你的 Bot 说话，事情在你自己的电脑上做。**

**[下载 Mac 版](https://github.com/monoedge-labs/heyroly-releases/releases/latest/download/HeyRoly.dmg)** · [更新记录](https://github.com/monoedge-labs/heyroly-releases/releases) · [反馈问题](https://github.com/monoedge-labs/heyroly-releases/issues) · [English](README.en.md)

</div>

每个 Bot 都有自己的名字、职责和一段对话。在 Mac 上说到一半，拿起手机就能接着说。

## 安装

**需要准备**

- 一台 Apple 芯片的 Mac，系统是 macOS 12 或更新的版本。
- Mac 上有一个装好并登录过的命令行 AI 工具，例如 Claude Code 或 Codex。
- 想在手机上用，需要 iOS 17 或更新的系统。

**Mac**

1. 下载 [HeyRoly.dmg](https://github.com/monoedge-labs/heyroly-releases/releases/latest/download/HeyRoly.dmg)，打开后把 HeyRoly 拖进“应用程序”。
2. 从“应用程序”里打开 HeyRoly。第一次打开会自动下载约 90 MB 的运行组件，菜单栏图标里显示“Poly 正在运行”就可以用了。

以后有新版本会自动提示，也可以在菜单栏里点“检查更新…”。0.2.7 及更早的版本收不到更新，需要下载新版覆盖安装一次。

**iPhone**：还在内测，通过 TestFlight 邀请安装，请找维护者要邀请。

## 把手机连上 Mac

两种方式选一种：

| 方式 | 在 Mac 的菜单栏里 | 在手机上 |
| --- | --- | --- |
| 用账号 | 点 HeyRoly 图标，选“登录账号…”，在网页上登录并核对配对码 | 在“设置 → 添加电脑”里登录同一个账号，选这台电脑 |
| 扫码 | 点 HeyRoly 图标，选“连接手机…” | 用相机扫码，核对地址后点“连接” |

扫码需要先在两台设备上安装 Tailscale，并登录同一个 Tailscale 账号。

## 运行组件没有装上

通常是下载时网络断了。先在菜单栏里点“启动 Poly”再试一次。还是不行，就打开“终端”，运行下面这行，装好后再点“启动 Poly”：

```bash
curl -fsSL https://github.com/monoedge-labs/heyroly-releases/releases/download/runtime/install.sh | bash
```

## 你的数据

- 对话保存在你的电脑和连着它的设备上，密钥只保存在电脑上。
- 你说的内容会发给所选模型的服务商。使用实时语音时，声音会发给你选的语音服务。
- 用账号连接手机时，请求经过账号网关转到你的电脑。
