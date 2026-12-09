# ZGB · ZCode ↔ ChatGPT 双向协作桥

ZCode 在侧边浏览器的 ChatGPT 对话里确认任务、接收指令、派发子任务，再逐条带证据上报。`REQUEST_ID` 关联请求和完整回复，回执上的 `已回 k/m` 显示汇报覆盖，启用 Stop hook 后，台账中未履行的义务会拦下回合结束。

## Windows 快速上手

1. 准备 ZCode 桌面版、ChatGPT 账号与 Python 3.10+。
2. 从 [v3.40.9 发布页](https://github.com/hunanfeizhai/zgb/releases/tag/v3.40.9) 下载 `zgb-v3.40.9-dist.zip`，解压后将整个 `zgb` 目录复制到 `%USERPROFILE%\.zcode\skills\`。
3. 要启用回合闸门，在 PowerShell 运行下面的 `--print-hooks` 命令。按压缩包内 `安装说明.txt` 把输出并进 `%USERPROFILE%\.zcode\cli\config.json` 的现有 hooks，保留已有事件，并确认 `enabled` 为 `true`。随后重启 ZCode。

   ```powershell
   python -I "$env:USERPROFILE\.zcode\skills\zgb\scripts\preflight.py" --print-hooks
   ```

4. 在工作目录运行自检，查看结尾是否为 `0 失败`。

   ```powershell
   python -I "$env:USERPROFILE\.zcode\skills\zgb\scripts\preflight.py" --dir "$PWD"
   ```

5. 在 **ZCode 的内嵌浏览器（IAB）** 里打开已登录的 ChatGPT 对话。在 ZCode 会话里输入 `zgb，帮我把这个需求发给 GPT，看它怎么说`。核对回复里的 `【本回复任务】` 和末行的 `REQUEST_ID`。

完整教程见压缩包内的 `安装说明.txt`、`zgb/QUICKSTART.md` 和 `zgb/references/setup.md`。

## 已知限制

交互依赖 ZCode 的 IAB 和当前 ChatGPT 页面结构。遇到账户切换提示时，桥会停止并等用户处理。任务消息通过你选中的 ChatGPT 对话发送。

[MIT License](LICENSE)