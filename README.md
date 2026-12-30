# today-offer-claims-registry

```yaml
skill: offer-claims-registry
repo: https://github.com/AlibabaDamo888/today-offer-claims-registry
for: Today (todayai.cn) local skill
category: marketing
what: "销售主张台账：把每条宣传说法、它的证据、必要披露、条款与复审日期记下来，并追踪当前在用的优惠（只追加、不改旧记录）。"
use_when:
  - "要对外宣称一个数字或效果，先留证据"
  - "整理所有在用的优惠和条款"
  - "被问「这个数字出处在哪」"
not_for:
  - "写广告文案（用 ad-creative-builder）"
  - "做定价方案（用 pricing-packaging-planner）"
triggers:
  - "把这个说法记入台账"
  - "这句宣传有证据吗"
  - "记录下在用优惠"
  - "这个数字出处在哪"
skill_path: ~/.today/skills/user/offer-claims-registry/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-offer-claims-registry.git ~/.today/skills/user/offer-claims-registry
commands:
  - "读 references/upstream-skill.md 的完整流程（aaron-he-zhu/aaron-marketing-skills）"
input: "宣传说法 + 证据；或优惠信息"
output: "主张台账条目 / 优惠记录"
runtime: "纯提示词"
upstream: https://github.com/aaron-he-zhu/aaron-marketing-skills
upstream_stars: "3330"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)（2026-12-28：3330 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-offer-claims-registry.git ~/.today/skills/user/offer-claims-registry
```

「把『3 天见效』这条记进台账：出处是 XX 报告」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/claims-ledger-schema.md
references/measurement-protocol.md
references/registry-event-protocol.md
references/runtime-invocation.md
references/upstream-skill.md
```

## 致谢

- 上游：[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
