# like07i

> 做拿来就能用的 AI 技能包，关注「让 AI 的产出不像 AI」。

## 开源项目

### designer-eye · 界面精修

去掉网页、H5、小程序和 App 的「AI 味」：先判断行业主题，再做 50 分制 UI 体检，给出可执行的修复清单与代码改法。

- 仓库：[like07i/designer-eye](https://github.com/like07i/designer-eye)
- **Theme First**：按行业（工业 / 母婴 / 金融 / SaaS / 电商……）决定色系、字体、密度与材质，不套同一个模板
- **50 分制体检**：色彩、密度、层次、状态、类型五个维度逐项打分
- **三档修复清单**：P0 / P1 / P2，附 CSS / Tailwind / SwiftUI / Compose 改法
- **审查脚本**：`scripts/ui-audit.js`

## 技能包怎么用

```bash
git clone https://github.com/like07i/designer-eye.git
```

把 `SKILL.md` 与 `references/` 目录放进你的 AI Agent 的 skills 目录即可。

## 关注方向

- UI / UX 诊断与界面精修
- AI 写作去味、电商文案、短剧分镜等实用技能包
