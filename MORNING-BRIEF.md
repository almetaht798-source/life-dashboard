# 🌅 晨间简报 (Morning Brief)

## 部署状态：✅ 已完成

---

## 任务配置

| 项目 | 值 |
|------|-----|
| 任务 ID | `081994b2-2450-4566-9596-2a663b558a2f` |
| 名称 | `custom-morning-brief-0730` |
| Agent | `dispatcher` |
| 执行时间 | 每天 07:30 (Asia/Shanghai) |
| 交付目标 | Telegram (@6201929890) |

---

## 报告结构

```
🌅 早安简报 | {日期}

🌤️ 天气
- 上海今日天气（温度/降水概率/建议）

📰 科技新闻精选
- 使用 web_fetch 抓取 intheworldofai.com 当日内容
- 输出 5-8 条重要新闻（标题 + 链接 + 1 句摘要）

📺 YouTube 新视频
- 检查订阅频道是否有新视频
- 输出 3-5 条推荐

✅ 今日待办
- 提醒用户查看 todo list

💡 每日一句
- 随机输出一个技术名言或激励语
```

---

## 自定义

### 修改时间
```bash
openclaw cron edit 081994b2-2450-4566-9596-2a663b558a2f --cron "0 8 * * *"
```

### 修改内容
直接给 bot 发消息：
- "在我的晨间简报中添加股票价格"
- "只关注 AI 新闻，移除 YouTube 部分"
- "添加 motivational quote"

### 禁用/启用
```bash
openclaw cron disable 081994b2-2450-4566-9596-2a663b558a2f
openclaw cron enable 081994b2-2450-4566-9596-2a663b558a2f
```

---

## 数据来源

- **天气**: wttr.in
- **科技新闻**: intheworldofai.com
- **YouTube**: YouTube API (需配置)
- **待办事项**: 待配置 (Todoist/Apple Reminders)

---

## 灵感来源

基于 [Alex Finn 关于改变生活的 OpenClaw 用例的视频](https://www.youtube.com/watch?v=41_TNGDDnfQ)

参考：https://github.com/hesamsheikh/awesome-openclaw-usecases/blob/main/usecases/custom-morning-brief.md
