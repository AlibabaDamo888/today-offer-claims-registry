---
name: offer-claims-registry
description: "销售主张台账：把每条宣传说法、它的证据、必要披露、条款与复审日期记下来，并追踪当前在用的优惠（只追加、不改旧记录）。用户说「把这个说法记入台账」时用。"
metadata:
  version: "today.1"
  today:
    category: marketing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# offer-claims-registry（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要对外宣称一个数字或效果，先留证据
- **用**：整理所有在用的优惠和条款
- **用**：被问「这个数字出处在哪」
- **不用**：写广告文案（用 ad-creative-builder）
- **不用**：做定价方案（用 pricing-packaging-planner）

## 怎么做

1. 一条说法一行：原文、出处（链接/数据）、披露语、适用条款、复审日期。
2. 证据类型标注：实测 / 用户提供 / 待补出处。
3. 优惠记清：内容、起止时间、条件、库存。
4. 只追加新记录，要改就加一条并注明取代哪条。

## 规则

- 没有出处的说法标「待补」，不默认可以对外说。
- 不删改旧记录。
- 数字和条款照原文记，不改写。
