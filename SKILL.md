---
name: huimaqiang
display_name: 金安基因·回马枪选股
display_name_en: Guijin Gene Stock Screener
description: "Use when the user asks to 选股 / 跑选股 / 用回马枪战法选股 / 找具备金安基因的标的. Runs a full-market A-share stock screen for stocks matching the 金安国纪(002636) gene — a genuine earnings reversal still early-to-mid in its re-rating (step ascent, washout not breaking the prior low, plenty of room below the 52-week high, moderate volume launch rather than a pumped high-flier). When the user types the short trigger word '选股', this skill is what to run."
description_zh: 用「金安国纪基因」筛全A股，找出业绩真反转、处于台阶式主升早中段、尚未走完到顶的标的，输出少而精的3-6只候选清单与基因对照。
description_en: "A-share stock screener that finds stocks matching the Guijin Guoji (002636) gene: genuine earnings reversal, early/mid step-ascent trend, not yet topped out. Returns a focused 3-6 candidate list with gene-match and rationale."
description_en: A-share stock screener that finds stocks matching the Guijin Guoji (002636) gene: genuine earnings reversal, early/mid step-ascent trend, not yet topped out. Returns a focused 3-6 candidate list with gene-match and rationale.
examples_zh:
- "选股"
- "用回马枪战法帮我选股"
- "找具备金安基因的股票"
 examples_en:
    - "Run the stock screener"
    - "Find A-shares matching the Guijin gene"
    - "Find stocks with the Guijin gene"
version: 1.0.0
author: "回马枪战法"
allowed-tools: "bash,python,workflow"
---

# 回马枪战法 · 金安基因选股

用户写「选股」（或"回马枪选股"）即触发本流程。目标：从全市场筛出具备**金安国纪(002636)** 基因的标的——一只在业绩真反转下、从底部台阶式上升、仍处主升中段、尚未走完的股票。

## 金安基因定义（5 条，全部满足才算 MATCH）

1. **业绩真反转**：净利润同比大增（>50%，或扭亏，或数倍增长），且增速显著快于营收（=经营杠杆，毛利率/净利率向上）。当前须处于盈利状态（PE 为正）。
2. **从底部台阶式上升**：摆动低点逐级抬高（不是单边暴拉，也不是深调后死猫跳）。
3. **洗盘不破前低**：上行途中回调不破上一级平台低点。
4. **仍处主升中段**：距 52 周高点尚有明显空间（回撤 >20%，越大越好）；未在高位透支后崩落。
5. **温和量能启动**：放量启动但非妖股式连续暴拉，市值偏小（30–150 亿）、股价偏低（1–20 元）更贴基因。

> 本质：找"正在起步的一波真业绩反转"，不是找已经涨完的高位股。宁缺毋滥——最终给 3–6 只。

## 数据源（务必用能用的，勿用被封的）

- **新浪全市场列表**：`http://market.finance.sina.com.cn/down/xls.php?symbol=hs_a&date=<YYYY-MM-DD>`（gbk，可下全 A 快照，含 code/name/trade/changepercent/mktcap/per/turnoverratio）。粗筛入口。
- **新浪财务页（逐股抓净利/营收同比）**：`money.finance.sina.com.cn/corp/go.php/vFD_FinancialGuideLine/stockid/{code}/ctrl/2026/displaytype/4.phtml`（gbk HTML，字段含毛利/主营利润率/净利率/ROE）。页面净利同比列不直接给——用**主营业务利润率 / 净利率 / ROE 作经营杠杆与反转的代理**。
- **东财日 K（技术结构）**：`http://push2his.eastmoney.com/api/qt/stock/kline/get?secid=0.|1.{code}&fields1=f1,f2,f3,f4,f5&fields2=f51,f52,f53,f54,f55,f56&klt=101&fqt=1&beg=20240101&end=20500101&lmt=600`（secid：深圳0.、上海1.）。json，klines 每行 = 日期,开,收,高,低,量。
- **❌ 东财 clist 批量接口（批量净利同比）持续被 IP 封禁**，勿试，改逐股抓新浪财务页。

**Python 路径**：`C:\Users\Allen\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`（本机）；若失败用 `load_workspace_dependencies` 取捆绑路径。网络请求务必带 UA + Referer + 重试，逐股抓取加 0.3–0.5s 间隔。

## 筛选流程（4 步漏斗）

### 第 1 步：全市场粗筛（新浪快照 → 候选池）
- 价格 1–20 元、市值 30–150 亿、PE 为正（>0）、非一字涨停。
- 加"资金关注"门槛压数量：换手率 2.5–12%（有资金关注但不是妖股）。目标 200 只上下。
- 若池子还太大，再加当日非极端 / 流动性过滤。

### 第 2 步：基本面反转筛选（逐股核对 → MATCH）
对候选池每只拉新浪财务页，判定三条：
- 净利同比大增（>50% 或扭亏或数倍）；
- 营收增长且净利增速快于营收（经营杠杆）；
- 毛利率 >15% 且向上 / 当前盈利。
大规模（>150 只）时用 workflow 拆 8 个子代理分批核对，每子代理只读财务页并返回结构化 MATCH/非MATCH + 关键数字（净利%、营收%、毛利趋势）。此步产出 20–30 只 MATCH。

### 第 3 步：技术形态确认（拉日 K → 筛到 3–6 只）
对每只 MATCH 拉东财日 K，量化基因：
- **52 周高低 / 距高回撤%**：回撤 <20% 淘汰（没空间）；>60% 且是高位崩落后反弹的警惕（不是从底起）。
- **180 日最大弹幅**：>150% 视为已透支，淘汰。
- **20/60 日涨跌**：深度破位（60日 -30% 以下且 0 均线上方）淘汰。
- **EMA5/13/34/55 排列**：多头（价>13>34）优先；0 均线上方（全空头）淘汰。
- **摆动低点抬高**：近 140 日每 ~12 日窗口取局部低点，看最近 3–4 个是否逐级抬高。抬高 + 距高有空间 = 最佳。
- **量能确认**：近 18 日放量启动（量能放大数倍）为佳；刚低位放量突破最像金安起涨点。

### 第 4 步：输出 3–6 只 + 基因对照
表格：代码 | 名称 | 现价 | 市值 | 净利/营收 | 距52周高 | 技术结构。
排在最前的要"最新鲜的启动 + 最大的空间 + 最干净的结构"。附：当前市场若为大跌日，属上行趋势内洗盘，契合金安回马枪买点逻辑，但要**等回踩不破前低再进**。明确提醒这是基因筛选不是保证上涨，PE 偏高（>60）的需业绩兑现支撑。

## 红线
- **宁缺毋滥**：基因不齐就少给，不给凑数。
- **只筛金安基因**，不做当日追涨、不做妖股打板。
- 数据源被封就换通道（clist→逐股新浪），**不硬啃被封接口**。
- 每只都要"净利/营收 + 距高 + 技术结构"三项齐了才上表，缺数据宁可标"待确认"。
