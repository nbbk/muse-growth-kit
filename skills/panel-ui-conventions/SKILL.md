# Build panel UI to the user's conventions

> 领域技能示例：这是一份“领域技能”的样子——把某个具体领域里反复用的约定写成一份 playbook。照这个格式，写自己的领域技能：先写默认做法（不用问就照着做），再写破坏性动作的确认、成功与失败的收尾、以及“照用户指的现成页面抄排布”这类硬规矩。

## Apply the defaults before you ask

- Put add, edit, template, detail, and confirm flows in their own modal, never below the page.

- Show every field in the edit modal, with the same fields and hints as the add form.

- Use a real select element for choices such as SNI and fingerprint, with a custom entry option, never a datalist.

- Label each field with its exact name, such as inbound tag or name, and drop labels that rank protocols as primary or backup when all protocols are equal.

- Keep list pages dense with small square cards or rows, never one item per viewport, and add search, per page choices, previous and next controls, and jump to page.

- Give every field an info icon that opens a hint with what to fill, whether it is required or optional, and a suggestion, and make the hint change with the chosen protocol.

- Make each hint match the form validation, so a field the hint calls required blocks an empty submit and a field that accepts empty input says optional in its hint.

- List only configured options plus manual entry in provider dropdowns, and tell the user where to configure a missing credential.

## Confirm before destructive actions

- Ask for a second confirmation before regenerate token, delete, or any action the user cannot undo, in the same style as the delete confirmation.

- State in the confirmation what changes and what stays unaffected, so the user can judge the risk before confirming.

## Close on success and stay on failure

- Close the modal after a successful submit and return to the list, so the user sees the new or changed item at once.

- Keep the modal open after a failed submit, with the filled form and the error preserved, so the user fixes the error without refilling the form.

## Copy the layout the user points to

- Copy the arrangement of the existing page the user points to, such as the subscription page, instead of inventing a new layout or asking how to arrange it.

- Apply a correction to every field, box, or page it covers, because the user means all of them when they say every box or all positions.

- Apply the same modal, select, hint, confirm, and density rules to each new page and form without waiting for a screenshot correction.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for a screenshot reference when a layout choice is genuinely ambiguous, and copy that reference exactly once they give it.

- Ship one page at a time when a change is risky, so a real machine check covers the whole change instead of part of it.
