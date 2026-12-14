# 小程序灵感库

微信小程序灵感库的推送文件夹：每次抓取/更新后，这里放的就是线上库当前最新的一份完整数据，NAS 上 `git pull` 就能拿到，不用再去线上空间一个个导出。

- **最后更新**：2026-12-14（从线上库导出；库内最新一批抓取是 2026-12-14）
- **总数**：839 条，id 1–839 连续，标题无重复，最新在前
- **分类**：派对 297、年轻人 361、工具 181
- **主体**：个人可做 598、需企业主体 219、需资质 22
- **抓取记录**：75 批，共 744 条（6 + 6 + 100 + 24 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 24 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 32 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8）
- **风险说明**：787 条带风险与注意，52 条（id 31–42，最早抓的两批，以及用户自加的游戏点子 id 351–390）暂无，由来如此，未改动

## 文件

- `ideas.json` — 全部 839 条灵感，最新在前，与根目录 `data/ideas-seed.json` 内容完全一致。
- `fetch-log.json` — 抓取记录（每批什么时候抓的、抓了哪几条），与根目录 `data/fetch-log-seed.json` 内容完全一致。

## 字段说明（每条灵感）

- `id`：编号；`title`：标题；`category`：分类（party 派对 / youth 年轻人 / tool 工具）
- `subject`：主体（personal 个人可做 / enterprise 需企业主体 / license 需资质）；`subjectNote`：主体与资质说明
- `why`：为什么推荐；`pitch`：一句话玩法；`how`：具体玩法
- `monetization`：怎么赚钱；`risks`：风险与注意
- `difficulty`：难度 1–3；`source`：来源（curated 策划 / fetched 抓取 / user 用户自加）；`createdAt`：入库时间
- `featured`：是否精选；`seen`：是否已看（线上库的标记，随导出带出）

## NAS 上怎么读

```bash
cd wechat-mini-program-inspiration-library
git pull
```

- 直接读数：用本文件夹的 `ideas.json` / `fetch-log.json` 即可，JSON 格式，程序和人都能直接读。
- 让本仓库的自部署版直接用这份数据：启动时把环境变量指过来——`SEED_PATH=./小程序灵感库/ideas.json`、`FETCH_LOG_SEED_PATH=./小程序灵感库/fetch-log.json`，或者把这两个文件复制覆盖 `data/ideas-seed.json`、`data/fetch-log-seed.json`。
- 注意：自部署版只在数据库为空时才导入种子。已经跑起来的 NAS（`data/app.db` 里已有旧数据）拉取后不会自动更新，须删一次 `data/app.db` 再重启，让它重新按新种子灌库——这会清空 NAS 本地的收藏/已看标记，线上库的不受影响。
