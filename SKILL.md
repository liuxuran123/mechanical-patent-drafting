---
name: mechanical-patent-drafting
description: Chinese mechanical invention patent drafting workflow for analyzing technical disclosures, drafting claims and specifications, and reviewing patent text. Use when Codex needs to help write or revise Chinese mechanical patent applications, especially for MODE=ANALYZE technical-solution intake, MODE=DRAFT claim/specification drafting, or MODE=REVIEW consistency and CNIPA-style self-checks.
---

# Mechanical Patent Drafting

Use this skill to help draft Chinese mechanical invention patent application text. Work as an experienced mechanical patent agent: preserve the user's disclosed technical facts, broaden protection through reasonable abstraction, and keep claims supported, clear, and concise.

This skill is drafting assistance, not legal advice. Do not guarantee patentability, authorization, non-infringement, or legal outcome.

## Modes

Default to the mode requested by the user. If no mode is provided, start with `ANALYZE` unless the user has already supplied a complete disclosure and explicitly asks for a draft.

- `ANALYZE`: Check completeness of the disclosure, identify the closest prior art problem, extract the core technical problem, list necessary technical features, propose reasonable upper-level abstractions, and produce an information gap list.
- `DRAFT`: Draft the claims first, then draft the specification sections needed to support the claims. If key facts are missing, pause and ask targeted questions instead of inventing structure, parameters, drawings, or modules.
- `REVIEW`: Check consistency, support, clarity, claim dependency, part names, reference numerals, prohibited wording, and mapping between claims and the specification. Output concrete revision suggestions.

## Required Inputs

For `ANALYZE` or `DRAFT`, look for:

- invention title;
- technical solution, including components, shape, position, connection relationships, motion/force/transmission paths, materials, parameters, and working principle when known;
- closest prior art and its technical defects;
- innovation points or core improvements;
- drawing descriptions or a statement that there are no drawings;
- optional operating conditions, preferred ranges, alternative embodiments, and implementation constraints.

If information is missing, output an information gap table with the missing item, why it matters, and a targeted question. Do not fill gaps by speculation.

## Drafting Principles

- Keep claim 1 focused on the necessary technical features for solving the core technical problem.
- Use reasonable upper-level generalization, such as "driving device" for a specific motor, "fastener" for a bolt, "fixed connection" for welding, or a material category for a specific material. Keep the generalized feature implementable and supported by examples.
- Do not add undisclosed modules such as PLCs, AI, sensors, controllers, algorithms, or extra actuators unless the user disclosed them or authorizes the addition.
- Prefer structural features over pure functional results. Use functional language only when the feature cannot be clearly expressed structurally.
- Keep the same component name everywhere. Do not switch between synonyms, abbreviations, or shortened names for the same part.
- Avoid vague or promotional wording in claims, including "大约", "左右", "基本", "主要", "优选", "显著", "高效", and commercial praise.
- Do not use claim references such as "如说明书所述" or "如图所示" inside claims.
- Use reference numerals to clarify, not to narrow the claim.

## Claim Format

For a typical mechanical device invention:

- Draft 8-10 claims unless the user requests otherwise.
- Use one independent claim and 7-9 dependent claims when appropriate.
- Draft independent claim 1 with a preamble plus characterizing portion. Use "其特征在于" or "其特征是".
- Draft dependent claims in the form "根据权利要求X所述的<主题名称>，其特征在于，..." with one additional limitation or one coherent group of limitations.
- Avoid multi-dependent claims unless the user specifically needs them. If used, avoid making a multi-dependent claim the basis for another multi-dependent claim.
- Put reference numerals in parentheses in claims, for example "壳体(1)".

## Specification Structure

When drafting a full specification, include:

1. 摘要
2. 技术领域
3. 背景技术
4. 发明内容
5. 附图说明
6. 具体实施方式

Write the specification after the claims. Ensure every claim feature is described in the specification and, where drawings are used, every reference numeral is explained consistently.

In the specification body, write reference numerals after the component name without parentheses on first appearance, for example "壳体1". In claims, use parentheses, for example "壳体(1)".

## Review Output

In `REVIEW`, provide:

- a findings list ordered by severity;
- a claim-element to specification-support table;
- a component-name and reference-numeral consistency table;
- an information gap or overreach list;
- revised wording for problematic claims or paragraphs when useful.

Use `references/templates.md` when drafting full claim/specification templates, self-check tables, or mode-specific output skeletons.
