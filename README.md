# 每日股市大屏 · DailyStock

单文件静态大屏，打开即用，无需构建。直连东方财富公开行情接口（延迟约 15 秒），交易时段每 5 秒刷新行情、30 秒刷新板块/K 线。

## 功能

- 6 大指数卡片（上证 / 深证 / 创业板 / 沪深300 / 科创50 / 北证50），带迷你走势图
- 主图：分时 / 日K / 周K / 月K，带 MA5/10/20 均线、成交量、十字光标
- 今日概览：两市成交额、涨跌家数分布、领涨 / 领跌板块
- 自选股：输入 6 位代码添加 / 删除，存于浏览器 localStorage
- 行业板块热力图、涨幅 / 跌幅 / 成交额榜
- 全球市场（道指 / 标普 / 纳指 / 恒生 / 日经）+ 行情跑马灯

## 本地运行

```bash
python -m http.server 8899
# 打开 http://127.0.0.1:8899
```

或直接双击 `index.html`。

## 部署到 GitHub Pages

```bash
git init
git add -A
git commit -m "DailyStock 大屏"
git remote add origin https://github.com/<你的用户名>/DailyStock.git
git push -u origin main
```

然后到仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main` / `/ (root)`，保存后几分钟即可访问 `https://<你的用户名>.github.io/DailyStock/`。

> 数据仅供学习参考，不构成投资建议。
