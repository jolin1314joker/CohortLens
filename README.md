<div align="center">
<img src="assets/logo.svg" width="112" height="112" alt="CohortLens"/>
<h1>CohortLens</h1>
<strong>分辨渠道结构变化与用户留存变化</strong><br/>
<em>Offline channel mix, retention and acquisition cost analysis</em>

![HTML](https://img.shields.io/badge/HTML-offline-08786f?style=flat-square) ![License](https://img.shields.io/badge/license-MITNC--1.0-153853?style=flat-square)
</div>

---

> [!CAUTION]
> 本项目使用 [MITNC-1.0](LICENSE)，附有主体使用限制，不等同普通 MIT。使用前请阅读完整条款。

---

## 两个渠道留存都提高了，为什么整体反而下降？

示例为虚构数据。站内搜索次日留存从 45% 升到 47%，外部分享从 20% 升到 22%。同期搜索用户占比从 80% 降到 20%，整体留存从 40% 降到 27%。固定各渠道各占一半后，留存从 32.5% 升到 34.5%。这是辛普森悖论的一个示例。

![交互看板](assets/preview.png)

---

## 使用

1. 下载 [index.html](index.html) 到本机，用浏览器打开。无需账号、服务端或依赖。
2. 切换渠道查看成本明细，回到全部渠道拖动权重滑块。导出数据可获取模板。
3. 按模板填写两期、两个渠道的 UTF-8 CSV 后导入。文件上限 64 KB，渠道名称须以字母或数字（含中文）开头，最长 12 字符，不能有逗号或引号。仅使用汇总数据，浏览器本地计算。

---

## 分析口径与验证

按新增人数计算实际留存；指定统一权重 w 后，标准化留存 = w × 渠道一留存率 + (1−w) × 渠道二留存率。成本按总消耗与总人数之比计算，不取渠道单价的算术平均。各期需完成次日观察，渠道互斥，口径一致。固定权重不能控制其他混杂变量，也不能代替随机实验。

复核：默认差异 −13 个百分点，标准化差异 +2 个百分点。将任一行回访人数改成大于新增人数，导入应报错并保留原值；支付人数为零时对应成本显示「—」。

---

## License

Copyright © 2026 Roies · [MITNC-1.0](LICENSE)
