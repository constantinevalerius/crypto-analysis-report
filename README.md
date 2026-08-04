# Crypto Analysis Report

加密货币市场多币种综合分析报告网站，按月份归档，支持分页展示 BTC、ETH、SOL、LTC、DOGE 等主流币种的技术面、基本面、新闻面和情绪面分析。

## 项目结构

```
crypto-analysis-site/
├── index.html        # 月份选择着陆页（密码保护）
├── june-2026.html    # 2026年6月报告（ETH/SOL/LTC/DOGE 四币种）
├── july-2026.html    # 2026年7月报告（BTC/ETH/SOL/LTC/DOGE 五币种）
├── august-2026.html  # 2026年8月报告（BTC/ETH/SOL/LTC/DOGE 五币种 · FOMC后市）
├── _redirects        # Netlify 配置
├── .gitignore
└── README.md
```

## 功能特性

- 📁 按月份归档，持续迭代
- 📊 多币种分页展示（BTC / ETH / SOL / LTC / DOGE）
- 🎯 清晰的投资决策卡片（BUY / SELL / HOLD）
- 📈 交互式 Chart.js 图表（雷达图、价格水平、多空对比、风险评估）
- 📋 每期含上月复盘对比
- 🔐 密码保护（纯前端，适合团队内展示）
- 🚀 连接 GitHub 自动部署到 Netlify

## 新增月份报告

1. 复制最新月份 HTML 文件，重命名为 `xxx-2026.html`
2. 更新数据和分析内容
3. 在 `index.html` 添加新的月份卡片
4. `git add . && git commit -m "Add xxx report" && git push`
5. Netlify 自动部署

## 本地预览

直接用浏览器打开 `index.html` 即可预览。

## 部署

本仓库连接 Netlify，每次 push 到 `main` 分支自动触发部署。

## 数据来源

- CoinGecko API
- RSI Hunter
- CryptoTakeProfit
- CoinXSight / TrendXBit
- Cryptonomist / OKX Orbit
- Sigloid / CoinLore / CoinPrediction / Bitget

## 免责声明

本报告基于公开市场数据整理生成，仅供内部参考，不构成任何投资建议。加密货币交易风险极高，可能导致本金全部损失，投资前请务必咨询专业金融顾问并谨慎决策。
