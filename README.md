# 能力展示 · capability-showcase

> 客户来访时，当面操盘的 **AI 能力演示界面**——不是对外官网，而是现场展示工具。

## 是什么
一屏陈列 FDE 的全部 AI 能力（按旗舰 / 重点 / 板块分层），点任意能力进入**详情页**：现状痛点 → AI 介入 → 核心能力 → 适用场景 → **真实界面演示**。

## 设计基线
- 视觉：观澜 VI（墨海蓝 `#071827` / 深澜蓝 `#0D355C` / 香槟金 `#C8A766` / 云白 `#F7F4EF`），思源宋体标题 + 思源黑体正文，通透留白风。
- 语言：**对客户的功能化表达，不出现内部代号/黑话**。
- 形态：纯静态 `index.html`（零依赖，双击或起静态服务即可）；详情页通过 `<iframe>` 嵌入兄弟模块的真实演示界面。

## 怎么打开
- 双击 `index.html`；或在 **fde-workbench 仓库根目录**起静态服务以让 iframe 正常加载兄弟模块：
  ```bash
  cd <repo根>            # fde-workbench/
  python3 -m http.server 8080
  # 打开 http://localhost:8080/00-能力展示/capability-showcase/
  ```

## 能力 → 真实演示界面 映射
| 能力 | 嵌入的真实界面（相对兄弟模块） |
|------|------|
| AI 内容工厂 | `https://ayannazgek-rgb.github.io/content-factory-demo/`（独立仓 content-factory-demo 的在线 demo，实时更新） |
| 社媒哨兵 | `05-出海/lumos-sentinel-demo/演示台.html` |
| 经营数据驾驶舱 | `03-经营操盘/xinyun-business-dashboard/company-dashboard.html` |
| AI 落地诊断 | `03-经营操盘/ai-landing-diagnosis/自行车零件厂/演示中心.html` |
| AI 落地协作台 | `03-经营操盘/ai-rollout-platform/index.html` |
| 经营本体建模 | `03-经营操盘/xinyun-palantir-ontology/新蕴国际流量模型阶段性总结.html` |
| 订单邮件抽取 | `03-经营操盘/ai-landing-diagnosis/自行车零件厂/演示/邮件抽取.html` |
| 招聘标准与评级 | `02-招聘/hr-recruit-agent/演示demo/演示台.html` |
| 规模化招聘触达 / 销售对话分析 / 咨询会话质量 / 数字员工底座 | 暂无现成界面 → 描述 + 示意图，标"界面完善中" |

## 怎么加 / 改一个能力
所有能力数据集中在 `index.html` 里的 `DATA` 对象。新增一条即多一个能力卡 + 详情页；有真实界面就填 `real`（相对仓库根的路径）字段。

## 状态
- **v1.0.0**（首个对外版本）：核心能力（内容工厂/社媒哨兵/经营驾驶舱）三套差异化版式 + 内容贴合示意图 + 详情页 iframe 真实界面；观澜 VI；按 impeccable 规范去 AI 套路。
- 待办：补齐其余能力的演示界面；换高清矢量 logo；示意图换真实产品截图；清理早期 mock 的孤儿 CSS。
