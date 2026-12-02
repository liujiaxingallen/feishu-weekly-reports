# feishu-weekly-report

[![GitHub stars](https://img.shields.io/github/stars/liujiaxingallen/feishu-weekly-reports?style=flat)](https://github.com/liujiaxingallen/feishu-weekly-reports/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)](#定时器)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757)](https://github.com/liujiaxingallen/feishu-weekly-reports)

装一次，之后每周自动出一份飞书周报：自己去翻群聊、邮件、日历、任务和云文档，按项目归类写成十段式文档，机器人把链接发到你飞书。没跑成会补跑，补不动会告警。

![feishu-weekly-report：doctor.py 自检输出与十段式结构](docs/demo.png)

*图为 `doctor.py` 真实运行输出（路径与 openId 已脱敏）与每期十段结构。*


## 它产出什么

一份固定结构的飞书文档，十段：

| 段 | 内容 |
|---|---|
| 一、关键事项 | 影响交付或节奏的 3~6 条 |
| 二、下周关注与提醒 | 带日期，紧急的标加急 |
| 三、项目动态 | 按项目分，一条一事 |
| 四、私聊沟通 | 按人分组，含「给自己的记录」 |
| 五、邮件进展 | 读正文提炼，不只列主题 |
| 六、我更新的文档 | 标题 + 链接 |
| 七、本周会议 | 来自日历，跳过纯个人日程 |
| 八、任务进度 | 未完成（带 deadline）、本周完成、群聊里的待跟进 |
| 九、高光时刻 | 本周整体 + 个人各一条，各配一个真实历史事件类比 |
| 十、祝福语 | 本周正向进展 + 下周期待 |

## 快速开始

```bash
# 1. 添加 marketplace
claude plugin marketplace add https://github.com/liujiaxingallen/feishu-weekly-reports

# 2. 安装插件
claude plugin install feishu-weekly-report@feishu-weekly-report

# 3. 让 Claude 装定时任务，或自己跑
bash <插件目录>/scripts/install.sh

# 4. 自检
python3 <插件目录>/scripts/doctor.py
```

安装脚本会检查环境、读你的 openId、扫群归纳项目候选（**由你勾选确认**）、写配置、按平台装定时器，最后跑自检。

## 数据从哪来

```mermaid
flowchart LR
  T[launchd / crontab / schtasks] --> G[guard.py 守卫]
  G --> D[拉六类数据]
  D --> C[按项目归类 + 成稿]
  C --> P[创建飞书文档]
  P --> M[机器人私聊发链接]
  M --> S[推进状态文件]
  G -. 失败 .-> R[补跑]
  R -. 仍失败 .-> A[飞书告警]
```

六类数据：消息（群聊 + 真人私聊，机器人通知会被剔除）、群名映射、工作邮件（按域名去噪）、日历会议、飞书任务、近期我拥有且编辑的文档。

## 为什么不是「让 AI 写一段周报」

| 常见做法 | 这个项目 |
|---|---|
| 每次手动贴聊天记录给 AI | 定时触发，自己去取数 |
| 只覆盖聊天记录 | 六个数据源交叉核对 |
| 生成一次就结束 | 状态文件控制时间窗，不重复不漏期 |
| 失败就断了 | 补跑 + 机器人告警 + 自检脚本 |
| 个人 prompt，别人用不了 | 可安装插件，配置外置，项目分类由使用者确认 |

作者实践口径：人工整理每期约 60–90 分钟（**本人回忆估算，没有逐期计时**），现在主要是核对结果。机器执行一次约 5–15 分钟，11 天跨度补跑会明显更久——时间是机器在跑，不等于人工耗时。

## 定时器

| 平台 | 机制 |
|---|---|
| macOS | launchd |
| Linux | crontab |
| Windows | 任务计划（schtasks） |

默认四个检查点：周四 20:50 / 22:30，周五 08:00 / 10:15。判断依据是状态文件里的上期截止日，不是当前时间，所以补跑和漏跑都能兜住。

## 前置条件

- 装了 Claude Code CLI，且能用（走你自己的网关或官方登录）
- 装了 `lark-cli` 并用**你自己的**飞书账号授权：`lark-cli auth login --recommend`
- 能访问你配置的模型网关

## 配置

`~/.claude/lark-weekly-config.json`，可调推送对象、触发时刻、补跑次数、项目归类、邮件黑名单。改完不用重装，脚本每次运行重新读。

项目归类是敏感项：`discover.py` 只产出候选，必须由你确认后写入，归纳错了要改。

## 排查

```bash
python3 scripts/doctor.py    # 全绿就没问题
python3 scripts/guard.py     # 手动跑一次
```

红灯按提示修。事故史和根因分析在 `references/TROUBLESHOOTING.md`，执行日志在 `~/.claude/lark-weekly-report.log`。

## English

A Claude Code plugin that generates an unattended weekly report from Feishu/Lark: it pulls group chats, real person DMs, work email, calendar events, tasks and recently edited docs, classifies them by project, writes a fixed 10-section document, publishes it and sends the link to your own chat. Failures are retried on a schedule, and if retries run out you get a bot alert instead of silence.

```bash
claude plugin marketplace add https://github.com/liujiaxingallen/feishu-weekly-reports
claude plugin install feishu-weekly-report@feishu-weekly-report
bash <plugin-dir>/scripts/install.sh
python3 <plugin-dir>/scripts/doctor.py
```

Requires `claude` CLI, `lark-cli` authorized with your own account, and your model gateway. Project classification is proposed by the installer and must be confirmed by you.

## 说明

- 数据范围只限 `lark-cli` 以你的身份能读到的内容；报告会写入你私人飞书文档，不外发。
- 自动生成不等于零风险，关键归类、日期和引用仍需自己扫一眼。
- 如果这个流程帮你省下每周一段时间，点个 Star 能让更多需要它的人搜到。

## License

MIT