# 千安画布 · AI 短剧工作室

千安画布是一款面向 AI 短剧创作的桌面工作台，用**无限画布**把脚本、角色与场景资产、分镜串在同一个可视空间里，让创作流程不再散落在文件夹和聊天记录中。

当前发布版本：**v0.3.9 绿色版（Windows 64 位，免安装）**

## 运行方式

1. 克隆或下载本仓库（主程序使用 Git LFS 存储，务必安装 [Git LFS](https://git-lfs.com/)）：

   ```bash
   git lfs install
   git clone https://github.com/lis212-cloud/QianAncavans.git
   ```

   如果已经克隆完才发现 `千安画布.exe` 只有一百多字节，那是 LFS 指针文件，补拉一次即可：

   ```bash
   git lfs pull
   ```

2. 双击 `千安画布.exe` 直接运行，无需安装。

3. 整个目录即完整运行环境，可任意拷贝到其他 Windows 电脑使用（请保持目录结构不变）。

## 目录结构

```
千安画布.exe                 主程序（LFS 大文件）
resources/app.asar           应用代码包
resources/app.asar.unpacked  原生模块（better-sqlite3 等）
resources/elevate.exe        权限提升辅助程序（LFS）
locales/                     语言资源
*.pak / *.dll / *.dat        Chromium 运行时文件
```

## 技术栈

- 桌面框架：Electron
- 界面：React 18 + @xyflow/react（无限画布）
- 状态与校验：zustand、zod
- 本地数据：better-sqlite3

## 系统要求

- Windows 10 / 11，64 位
- 建议可用内存 8GB 以上（画布节点较多时更流畅）

## 说明

- 本仓库仅发布打包后的绿色版程序，不含源码。
- 第三方组件许可见 `LICENSE.electron.txt` 与 `LICENSES.chromium.html`。
- 遇到问题或想反馈建议，欢迎在 [Issues](https://github.com/lis212-cloud/QianAncavans/issues) 中留言。