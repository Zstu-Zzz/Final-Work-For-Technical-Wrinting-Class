# 评审报告（review-report）

## 范围与来源

- 评审文件：`user-guide.md`（任务一「桌面与多任务管理」、任务二「系统设置与个性化」）
- 产品背景：HarmonyOS 7 简易操作指南，面向 HarmonyOS 7 新用户
- 已验证来源：
  - 同仓库的 `README.md`、`quick-start.md`、`faq.md`
  - `images/` 目录下的 6 张示意图
  - HarmonyOS 7 官方帮助（待补充具体链接）

## AI 评审与我的决定

- 工具 / 日期：Trae（AI 助手）/ 2026-12-25
- 评审任务：检查 `user-guide.md` 的步骤是否清晰、术语是否一致、结果是否可验证。

| 建议 | 决定 | 理由 |
|------|------|------|
| 将「更换主题」与「更换壁纸」合并，避免「设置 → 桌面和壁纸」导航步骤重复 | 接受 | 合并后更简洁，未改变事实与界面名称 |
| 为每项操作补充示意图，帮助读者定位界面元素 | 接受 | 新增 `images/` 下 6 张示意图并在正文引用 |
| 「分屏」「小窗」等操作的结果验证需真机确认 | 保留原样并标注 | 无真机，无法实测，记录为「未测试」 |

## 反馈与检查

- Session 7 PR 链接；[(https://github.com/Zstu-Zzz/Final-Work-For-Technical-Wrinting-Class/pull/1)] 
- 同伴反馈：`[The content is clear, and the questions are well chosen. I suggest reading through it once more to check the English wording and formatting]`
- 实际检查与结果：
  - README → user-guide.md / faq.md 的相对链接：已核对，可用。
  - 图片引用路径 `images/*.png`：已核对，文件均存在。
  - 分屏 / 小窗 / 主题壁纸等任务的实际设备操作：未测试（无 HarmonyOS 7 设备）。

## 限制

- 无 HarmonyOS 7 真机，任务步骤中的「结果验证」未能实测，状态为「未测试」。
- 界面名称（如「桌面和壁纸」「声音和振动」）基于通用命名，需在真机上核对。
