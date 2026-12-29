<div align="center">

<img src="docs/images/logo.webp" width="112" alt="HeyRoly 的标志，一只头顶铃钮的水母">

# HeyRoly

**在 Mac 和 iPhone 上跟你的 Bot 说话，事情在你自己的电脑上做。**

**[下载 Mac 版](https://github.com/monoedge-labs/heyroly-releases/releases/latest/download/HeyRoly.dmg)** · [能做什么](#能做什么) · [安装](#安装) · [更新记录](https://github.com/monoedge-labs/heyroly-releases/releases) · [English](README.en.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.webp">
  <img src="docs/images/hero-light.webp" alt="Mac 上，报错管家说明了下单页白屏的原因，正在等用户批准两条命令；iPhone 上是同一批 Bot 的对话列表">
</picture>

</div>

每个 Bot 都有自己的名字、职责和一段对话。你可以问写作搭子“这段开头为什么读着别扭”，听完解释再让它改一版；第二天打开同一段对话，接着说“第二句再短一点”，它还记得前面的内容。

在 Mac 上说到一半，拿起手机就能接着说：两边看到的是同一批 Bot 和同一段对话。

## 能做什么

<table>
  <tr>
    <td width="33%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/approve-dark.webp">
        <img src="docs/images/approve-light.webp" alt="对话里的批准卡片，列出要执行的两条命令">
      </picture>
    </td>
    <td width="33%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/edit-dark.webp">
        <img src="docs/images/edit-light.webp" alt="修改 Bot 的卡片，写着新名字和新职责">
      </picture>
    </td>
    <td width="33%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/images/card-dark.webp">
        <img src="docs/images/card-light.webp" alt="让用户选地点和人数的卡片">
      </picture>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>重要的事由你批准</b><br>Bot 请求批准时，你能看到完整的命令，在 Mac 或手机上都可以处理。</td>
    <td valign="top"><b>说一句就能管理 Bot</b><br>新建、改名、改职责或删除，看过卡片，点了才生效。</td>
    <td valign="top"><b>点一下就能回答</b><br>需要你选择或填写时，Bot 会给出卡片，点完接着往下做。</td>
  </tr>
</table>

试着这样说：

| 你说 | 接下来 |
| --- | --- |
| “建一个整理邮件的 Bot” | 看过卡片点“创建”，新 Bot 就出现在首页 |
| “工作日早上 9 点汇总昨天的报错” | 到点自动运行，结果回到这段对话，电脑需要开着 |
| “记住：周报先写结论” | 以后跟这个 Bot 说话都会带上，随时可以修改或删除 |
| “@写作搭子 登录失败的提示怎么写更友好” | 写作搭子的回答会送回当前对话 |

另外还可以：

- **同时连几台电脑**：手机上的 Bot 会按电脑分组。
- **打电话**：在 iPhone 上直接跟 Bot 通话，挂断后留下通话记录。
- **找以前的会话**：在“设置 → 插件”里启用后，可以搜索电脑上的历史会话，把内容引用到对话里。

## 安装

**Mac**

1. 下载 [HeyRoly.dmg](https://github.com/monoedge-labs/heyroly-releases/releases/latest/download/HeyRoly.dmg)，打开后把 HeyRoly 拖进“应用程序”。
2. 从“应用程序”里打开 HeyRoly。第一次打开会自动下载约 90 MB 的运行组件，菜单栏图标里显示“Poly 正在运行”就可以用了。

以后有新版本会自动提示，也可以在菜单栏里点“检查更新…”。0.2.7 及更早的版本收不到更新，需要下载新版覆盖安装一次。

**iPhone**：通过 TestFlight 邀请安装，请找维护者要邀请。

**需要准备**

- 一台 Apple 芯片的 Mac，系统是 macOS 12 或更新的版本。
- Mac 上有一个装好并登录过的命令行 AI 工具，例如 Claude Code 或 Codex。
- 想在手机上用，需要 iOS 17 或更新的系统。

**把手机连上 Mac**，两种方式选一种：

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

## 目前的限制

- 手机锁屏或离开应用一会儿之后，收不到新的批准通知，打开应用就能看到。
- Mac 版没有语音和通知。

## 反馈问题

遇到问题或有想法，请写在[这里](https://github.com/monoedge-labs/heyroly-releases/issues)。
