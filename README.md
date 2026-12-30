# BEC Vantage 中级 · 备考站

面向 2027 年 5 月 BEC Vantage（剑桥商务英语中级，CEFR B2）的静态学习网站。

**线上地址（GitHub Pages）：https://yangcm813.github.io/bec-vantage/**
纯前端、零外部请求、可离线单文件打开，进度存 localStorage。

## 入口

| 文件 | 用途 |
| --- | --- |
| `index.html` | 多文件版（读 style.css / app.js / data/*.js） |
| `BEC题库.html` | 单文件版，`node build-single.mjs` 生成 |
| `部署包/index.html` | 上传托管用（单文件版副本） |

## 模块

| 标签 | 内容 | 数据文件 |
| --- | --- | --- |
| 首页 | 倒计时、考试结构、六份资料怎么用、今日安排 | — |
| 词汇 | 120 词：英式音标、词性、中文、英文释义、搭配、例句、考查场景、星级；词卡 / 自测（词义四选一、拼写）；收藏、已掌握 | vocab-finance / marketing / management.js |
| 阅读 | 6 个 Part 题型技巧 + 8 组原创练习 56 题（Part 1~6） | reading.js |
| 听力 | 3 个 Part 技巧 + 4 组文字稿练习 26 题（无音频） | listening.js |
| 写作 | Part 1×2、Part 2×2 共 4 篇范文与点评、4 个模板、常用表达；作文自动保存本机、字数统计 | writing.js |
| 口语 | Part 1 十问、Part 2 十个话题范文、Part 3 四个任务、功能表达、25 个话题抽签 | speaking.js |
| 计划 | 四阶段（2026-12-30 → 2027-05-23）、六份资料用法、每周节奏、每日分配、可勾选任务 | plan.js |

## 数据格式要点

- 词汇：`window.BEC_VOCAB = (window.BEC_VOCAB||[]).concat([{w,ipa,pos,cn,en,col,ex,exCn,tags,star}])`
- 阅读/听力：`{intro|note, parts[], sets:[{id,part,title,text|script,questions:[{q,options,answer,explain} | {q,answers,explain}]}]}`
- 写作：`{intro,rubric,tasks[{id,part,type,title,prompt,wordRange,model,comments,useful,selfCheck}],phrases,templates}`
- 口语：`{intro,parts,part1[{q,samples}],part2[{topic,prompts,structure,sample,phrases}],part3[{task,ideas,followup,sample}],phrases,topics}`
- 计划：`{goal,start,exam,examNote,materials,phases,weekly,daily,tips}`

## 改完重打包 / 部署

```powershell
node build-single.mjs
copy BEC题库.html 部署包\index.html
$env:TCB_ENV_ID="你的环境ID"
$env:TCB_API_KEY="服务端 API Key"
node deploy-cloudbase.mjs
```

线上托管在 GitHub Pages：仓库 https://github.com/yangcm813/bec-vantage ，main 分支根目录的 index.html 即单文件版，推上去后自动构建。更新方法：本地重新 build 后，用 GitHub API（contents/index.html，带 sha）或 git push 覆盖 index.html 即可。

## 内容来源说明

网站内的题目、范文、听力文字稿、例句均为按 BEC Vantage 考试结构原创编写，**不含**《剑桥 BEC 真题集》《新编剑桥商务英语》《Business Benchmark》《口试手册》等版权书的原文；拿到电子版后可逐本摘录导入。

## 考期

- 2026 年（NEEA 公告）：BEC 中级笔试 5 月 23 日上午，口试 5 月 23 日下午 / 5 月 24 日；报名 3 月 11 日 10 时 — 3 月 17 日 16 时。
- 2027 年：以 bec.neea.edu.cn 公告为准（站内倒计时按 2027-05-23 估算）。
