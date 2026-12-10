# 热点监控部署说明

- 基于 TrendRadar 模板（保留原有项目许可和署名）。
- 热榜：仅微博（用户确认不关注百度、知乎）；关键词见 config/frequency_words.txt。
- 仅关键词筛选；不启用 RSS、AI 分析、AI 翻译或主动联网搜索。
- 增量报告模式。配置 S3 兼容远程存储之前，GitHub Actions 的临时本地数据库不能保证跨运行去重。
- 飞书通知使用 Actions secret FEISHU_WEBHOOK_URL，禁止把真实 webhook 写入仓库。
- 外部定时：cron-job.org 每小时整点（Asia/Shanghai）通过 API 触发 Get Hot News；保留 workflow_dispatch，关闭 GitHub 内置 cron，避免重复。保留上游7天签到机制，长期运行建议 Docker。
- 若没有命中关键词，正常增量运行可能不推送。需结合运行日志区分无匹配和发送失败。
- 当前仅配置文件就绪，尚未确认 Secret、远程存储或实际推送。
- 热榜信息仅作为人工核验线索，不自动发微博。

## 外部定时切换（2026-12-10）

- 原 GitHub 内置定时器未产生 schedule 运行记录，修改 cron 及本人提交后仍未观察到自动触发。
- cron-job.org 的 POST dispatch 测试返回 HTTP 204，GitHub run 48464255098 于北京时间 11:25:32 启动并成功结束。用户截图确认任务已保存并启用，计划首次正式触发北京时间 12:00。
- GitHub 内置 schedule 已移除，手动和 API dispatch 保留；不改签到、关键词、飞书凭证或存储配置。
- 真实外部自动定时执行尚待验证。外部服务保存仅限本仓库 Actions 读写的令牌；不得将令牌写进仓库，泄露时撤销并更新。HTTP 204 仅表示请求受理，实际执行以 Actions 结果为准。
- 尚无远程存储，跨次增量去重不能保证。
