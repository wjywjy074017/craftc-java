# CraftC Java

专注 Java 语言的本地桌面 IDE：OpenJDK 17 编译运行、Eclipse JDT LS 语义补全与诊断、项目模板与 AI 助手。

## 专属定制

- 语言：J（只保留该语言的专属工作台、模板、运行时、语言服务与 AI 规则）
- 工具链：Java 17 · javac + JVM · JDT LS
- AI 助手：完整保留（兼容 OpenAI 接口，默认 DeepSeek；流式输出、多轮上下文、Diff 预览、快照与原子应用、本地响应缓存、Token 统计），并按 J 语言专门定制。
- 界面：低饱和 Claude 风格（暖纸底色、墨色文字、陶土主色与衬线标题，白天 / 黑夜主题）。

## 下载安装

- 下载页：<https://wjywjy074017.github.io/craftc-java/>
- 安装包：CraftC-Java-0.5.9-Setup-x64.exe（196.8 MB）
- SHA-256：`2edfaa151326547b071f6419df8d70bc1942958dc142e2a9951b647efa783681`
- 发布页：<https://github.com/wjywjy074017/craftc-java/releases>

## 从源码构建

```powershell
$env:CODEX_MCP_NODE_PATH = '<path-to-node.exe>'
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\package-windows.ps1 -Architecture x64 -Product java -CompressionLevel 9
```

## 项目结构

```text
src/                 React 渲染层、编辑器、终端、AI 面板与调试界面
electron/            Electron 主进程、语言引擎、LSP、调试与 AI 服务
shared/              主进程与渲染层共享类型与产品配置（product.ts）
products.json        四款专属版的产品定义（名称、语言、仓库、更新通道、运行时裁剪）
scripts/             打包、签名、安装升级与发布清单脚本
docs/                GitHub Pages 下载页与 updates/latest.json 更新清单
```

## 许可证

本项目自有源码采用 MIT License 开源；内置第三方组件适用各自的许可证。
