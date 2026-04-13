# 个人工具箱

## 桌面软件

* macOS 容器管理（替代 Docker Desktop）：[OrbStack](https://orbstack.dev/)
* macOS 鼠标平滑和滚动设置：[Mos](https://github.com/Caldis/Mos)
* 文件分布式同步：[Resilio Sync](https://www.resilio.com/sync/)
* Claude Code / Codex 等
    * 配置管理：[CC Switch](https://github.com/farion1231/cc-switch/)，支持WebDav 同步
    * 单仓库多会话 + UI：[Conductor](https://conductor.build/)，[Superset](https://superset.sh/) 或者 Cline Kanban
    * Skills 管理：[Skills Manager](https://github.com/xingkongliang/skills-manager/)
    * iOS 远程控制：[Paseo](https://paseo.sh/) 、[Moshi](https://getmoshi.app/)（其实是终端模拟器，但是特别为 Coding Agent 优化，好用）
    * tmux 多agent管理：[ShawnPana/smux](https://github.com/ShawnPana/smux)
    * 跨节点跨Agent的卡片式记忆系统：[memex](https://github.com/iamtouchskyer/memex)
* Pi Coding Agent：我的新爱
    * Packages: https://shittycodingagent.ai/packages
        * [npm:pi-mcp-adapter](https://www.npmjs.com/package/pi-mcp-adapter): 让 pi 支持 mcp server
        * [npm:pi-web-access](https://www.npmjs.com/package/pi-web-access)：让pi使用 exa 等搜索接口
        * [npm:pi-btw](https://www.npmjs.com/package/pi-btw): 支持 /btw
        * [npm:pi-tool-display](https://www.npmjs.com/package/pi-tool-display)：更优雅的Tool 结果展示
        * [npm:pi-rtk-optimizer](https://www.npmjs.com/package/pi-rtk-optimizer)：使用 RTK 节约 bash 工具的 tokens 数量。（需要安装RTK）
        * [npm:@markrenn/pi-sub-bar](https://www.npmjs.com/package/@marckrenn/pi-sub-bar)：在status bar 中显示各个服务商的 Quota Usage
        * [npm:@tmustier/pi-usage-extension](https://www.npmjs.com/package/@tmustier/pi-usage-extension)：显示精细的用量
        * [npm:pi-command-history](https://www.npmjs.com/package/pi-command-history)：command 历史
        * [npm:pi-multi-pass](https://www.npmjs.com/package/pi-multi-pass)：支持服务商多账号轮转，比如白嫖多个 Codex 免费账号。暂时用不上。
    * SubAgent：https://github.com/ninehills/pi-interactive-subagents (修正了少量问题）
        * 安装后让pi执行：`将 ~/.pi/agent/git/github.com/HazAT/pi-interactive-subagents/agents cp到 ~/.pi/agent/agents，并将模型使用sed命令统一修改为 kimi-coding/k2p5，去掉worker.md 的thinking: minimal` （模型使用你的模型）
        * export PI_SUBAGENT_MUX=cmux|tmux|zellij|wezterm （选择你的环境，cmux 最简单）
        * 测试：/subagent worker echo helloworld
        * 使用 /subagent_lists 查看目前的subagent

* Agent Desktop 应用
    * Codex Desktop（不支持 x86 mac）
    * [cmux](https://github.com/manaflow-ai/cmux)：工作区管理，以终端为主。
* 笔记管理：[Obsidian](https://obsidian.md/)
    * [claudesidian](https://github.com/heyitsnoah/claudesidian) : 结合 Claude Code + Obsidian，核心是有完整的 PKM 流程。这个项目本质是 Vault Template，不是插件。可参考。
* IDE: Trae 免费版，送的代码补全足够，而且 Trae 比 VSCode 要漂亮很多。
* 文献管理：Zotero
    * 同步使用 WebDAV（用 alist 挂载 OneDrive 来做 webdav 后端）
* Markdown 编辑器: Typora 
* 虚拟局域网：Tailscale 使用 [yangchuansheng/ip_derper](https://github.com/yangchuansheng/ip_derper) 实现国内免备案 Derper 服务。
* Clash 客户端：[ClashMac](https://github.com/666OS/ClashMac)
* 终端：[Ghostty](https://ghostty.org/)
    * fix terminfo issue: <https://ghostty.org/docs/help/terminfo#ssh>

## 自托管服务

* [hermes-agent](https://github.com/nousresearch/hermes-agent)：比 OpenClaw 稳定一点，但是区别不大
* [Karakeep](https://github.com/karakeep-app/karakeep): 托管的 Reading list + bookmark 应用，LLM 生成 tags，好用多用。
* [alist](https://github.com/AlistGo/alist)：WebDAV服务，后端我选的 OneDrive，用来做 Zotero等的同步。


## 订阅服务

* Obisidian Sync: $48/year
* MonoCloud 200G: ¥299/year
* ChatGPT Plus: $20/month （性价比比较高）
* Claude Pro: $20/month（容量太少，但是 Opus 太强）
* Copilot Pro+: $39/month（有 Opus/GPT，用量较大）
* Office 365 Home: ¥300/year（PDD）
* 微信读书：¥19/month
* iCloud 2T: ¥68/month
* 爱奇艺星钻：¥240/year（PDD）
* ClawCloud：$8/month