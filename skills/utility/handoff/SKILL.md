---
name: handoff
description: 把当前对话压缩成交接文档，供下一个 agent 接手继续工作。
argument-hint: "下一个会话要用来做什么？"
disable-model-invocation: true
---

写一份交接文档，总结当前对话，让全新的 agent 能接着干。保存到用户操作系统的临时目录（`$TMPDIR`，没有则 `/tmp`；Windows 用 `%TEMP%`），不要放在当前工作区。

文档中要包含「建议使用的 skills」一节，写明下一个 agent 该调用 Skill 工具加载哪些 skill。

不要重复其他产物（规格、计划、ADR、issue、提交、diff）里已有的内容，用路径或 URL 引用即可。

脱敏处理 API key、密码、个人信息等敏感内容。

如果用户传了参数，把它当作下一个会话的关注点描述，据此调整文档内容。