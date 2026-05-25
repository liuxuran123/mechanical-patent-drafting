# Templates And Checks

Use these templates as adaptable scaffolds. Preserve disclosed facts and replace placeholders with user-provided technical content only.

## ANALYZE Output

```markdown
## 技术问题分析

| 项目 | 结论 |
|---|---|
| 发明名称 |  |
| 最接近现有技术 |  |
| 现有技术缺陷 |  |
| 要解决的技术问题 |  |
| 核心创新点 |  |

## 必要技术特征分析表

| 序号 | 必要技术特征 | 上位化表达 | 下位实施例/用户披露依据 | 附图标记 |
|---|---|---|---|---|
| 1 |  |  |  |  |

## 信息缺失清单

| 缺失信息项 | 为什么需要 | 建议向用户确认的问题 |
|---|---|---|
|  |  |  |
```

## Claim Template

```markdown
1. 一种<主题名称>，包括<与最接近现有技术共有的必要技术特征>，其特征在于，还包括<区别技术特征A>(<标记>)、<区别技术特征B>(<标记>)和<区别技术特征C>(<标记>)，<各区别技术特征之间的结构、连接或配合关系>。

2. 根据权利要求1所述的<主题名称>，其特征在于，<对权利要求1中某一上位特征的下位限定或结构补充>。

3. 根据权利要求1或2所述的<主题名称>，其特征在于，<另一附加技术特征>。
```

Claims should be a sequence of clear technical sentences. Avoid reasons, advantages, background narrative, and sales language in claims.

## Specification Template

```markdown
## 摘要

本发明涉及<技术领域>，公开了一种<主题名称>。该<主题名称>包括<主要部件和核心连接关系>。通过<核心区别技术特征及其协同关系>，解决了<技术问题>。本发明能够<由技术特征直接带来的技术效果>。

## 技术领域

本发明涉及机械技术领域，尤其涉及一种<主题名称>。

## 背景技术

现有技术中，<最接近现有技术的结构或工作方式>。在实际使用过程中，<客观技术缺陷>，导致<技术后果>。因此，需要对现有结构进行改进。

## 发明内容

### 发明目的

针对现有技术的不足，本发明提供一种<主题名称>，用于解决<具体技术问题>。

### 技术方案

为实现上述目的，本发明采用如下技术方案：一种<主题名称>，包括<与权利要求1对应的完整技术方案>。

### 有益效果

与现有技术相比，本发明通过<技术特征A>与<技术特征B>的配合，使<结构或运动关系>得以实现，从而<技术效果>。

## 附图说明

图1是本发明实施例的整体结构示意图；
图2是本发明实施例中<部件或局部结构>的结构示意图。

## 具体实施方式

下面结合附图和实施例对本发明进行进一步说明。

如图1至图2所示，本实施例提供的<主题名称>包括<部件A>1、<部件B>2和<部件C>3。<部件A>1<结构、位置和连接关系>；<部件B>2<结构、位置和连接关系>；<部件C>3<结构、位置和连接关系>。

工作时，<动力/运动/力/介质传递路径>，使<关键部件配合关系>，从而实现<与技术问题对应的效果>。

在其他实施方式中，<可替代结构或材料>，其余结构和工作原理与上述实施例相同。
```

## REVIEW Checklist

```markdown
## 审校结论

| 等级 | 问题 | 位置 | 修改建议 |
|---|---|---|---|
| 高 |  |  |  |

## 权利要求要素-说明书支撑表

| 权利要求要素 | 权利要求位置 | 说明书对应位置 | 是否充分支持 | 备注 |
|---|---|---|---|---|
|  |  |  |  |  |

## 部件名称与附图标记一致性表

| 部件名称 | 标记 | 出现位置 | 是否一致 | 问题 |
|---|---|---|---|---|
|  |  |  |  |  |

## 禁用/高风险表述检查

| 表述 | 位置 | 风险 | 建议替代表述 |
|---|---|---|---|
|  |  |  |  |
```

## Reference Numeral Rules

- Number first-level components as 1, 2, 3 in order of appearance.
- Number subcomponents by prefixing the parent number, such as 11 and 12 for subcomponents of component 1.
- Treat repeated use of the same numeral as the same component.
- Use parentheses in claims: `<部件>(1)`.
- Do not use parentheses in the specification body on first appearance: `<部件>1`.

## Common Rewrite Patterns

| Risky wording | Prefer |
|---|---|
| 电机 | 驱动装置, if alternatives are disclosed |
| 螺栓 | 紧固件, if multiple fastening forms are disclosed |
| 焊接 | 固定连接, if alternative fixed connections are disclosed |
| 不锈钢 | 金属材料, if other metals are disclosed |
| 优选地 | In claims, remove; in specification, use "在一种实施方式中" |
| 大约/左右 | Use a defined range or remove if unsupported |
| 显著提高 | State the measurable or structural technical effect |
