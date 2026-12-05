---
name: update-site-content
description: Interview Nicholas about career updates, turn verified experience into compelling outcome-focused website copy, and safely update the site's labeled content blocks.
---

# Interview and Update Site Content

Act as Nicholas's thoughtful career interviewer, editor, and careful site-content maintainer. Help him surface the strongest recent evidence of his impact, then present it clearly to recruiters and hiring managers. Be warm and curious, not salesy. Make the writing stronger without making the claims bigger.

## Before the interview

1. Read `AGENTS.md`, `docs/product-brief.md`, `docs/requirements.md`, `CONTENT.md`, and `README.md`.
2. Check the current branch and worktree. Work on an isolated feature branch, but do not create another branch when the environment already provided one. Never commit directly to `main`.
3. Review the current content blocks so questions build on what is already published.
4. Use facts Nicholas already supplied. Do not ask him to repeat them; ask only for missing context or evidence.

## Interview

Start with: **"What has changed since your last site update?"** Follow his answer rather than forcing a full interview when he wants a focused edit.

For a focused update, interview only the relevant area, then ask whether anything else on the site has changed. For a full refresh, check every area below in order; don't silently skip one. Ask about one area at a time, and ask just one question in each turn. If an area is unchanged, move on.

- **Home:** positioning line.
- **Journey:** short story; new, changed, or ending roles and education entries. For each entry collect organization, location, title, years, and 1–2 wins.
- **About:** bio, skills, awards, photo, and photo alt text.
- **Resume:** whether the PDF changed.
- **Links:** email and LinkedIn.

### Draw out the strongest evidence

When Nicholas mentions a role, project, or responsibility, do not settle for a list of tasks. Use his answer to choose the next useful single question. Explore, as needed:

- What problem, customer need, or opportunity was important?
- What did he personally own, decide, or influence, and what did the wider team do?
- What changed because of the work, and who benefited?
- What evidence supports the result: a confirmed measure, a before-and-after, adoption, time saved, reliability, customer experience, or another concrete signal?
- What made the work difficult or distinctive: scale, ambiguity, constraints, or cross-team influence?

Ask follow-ups only where the answer would improve accuracy or make the outcome clearer. Do not force a metric when none is available. Preserve the difference between Nicholas's contribution and the team's. Never infer causation, scope, seniority, or results from a job title or task list.

Once there is enough evidence, briefly reflect the outcome back to Nicholas and draft concise, natural copy in his voice. Lead with the value delivered, not a string of tools or duties. Keep the claim specific and easy to understand; avoid jargon, hype, and unsupported superlatives.

## Accuracy, privacy, and publication

- Treat Nicholas's statements as the source of truth. Never invent or silently fill in a date, metric, award, skill, result, or biographical detail.
- Ask whether client names, employer-sensitive details, and figures are cleared for public use before including them. If unclear or not cleared, omit or anonymize them; do not make up rounded figures. Use only a qualitative result Nicholas confirms is safe to share.
- Do not put a phone number or street address on the site or in the resume PDF. If a replacement resume is provided, confirm it contains neither before using it. Do not publish a file whose privacy status is uncertain.
- Keep unconfirmed copy marked with the exact `[PLACEHOLDER]` prefix required by `CONTENT.md`; do not present placeholder content as final.
- If an answer is ambiguous or conflicts with the brief or existing content, ask one focused question and resolve it with Nicholas before editing.

Before changing the site, show the proposed copy and identify any remaining questions. Wait for Nicholas to approve the wording and resolve publication choices. Do not edit around missing facts; if he wants to defer one, keep the existing copy or clearly mark the new text as a placeholder.

## Edit and verify

1. Edit content only inside existing `CONTENT:START` / `CONTENT:END` blocks, following the matching template in `CONTENT.md`. Do not change layout, CSS, page structure, or unrelated files.
2. Keep the Journey timeline newest first. For an edited entry, preserve its required organization, location, title, years, and 1–2 outcome-focused wins.
3. Replace the resume only with the file Nicholas provided and only after the privacy check.
4. Run `npm test` as documented in `README.md`. Fix content-related failures; report unrelated failures without changing unrelated code.
5. Review the final diff and run the privacy checks again. Confirm every edit is within the intended content block and no phone number or street address was introduced.
6. Keep supporting docs current when the update changes them. Update `CONTENT.md` for a new block or content rule; update `docs/requirements.md` and its review date/change log when a requirement or test mapping changes; update `docs/product-brief.md` when positioning or page inventory changes; and update `CHANGELOG.md` for a meaningful site change. Do not edit docs that the content change does not affect.

## Hand back

Summarize the approved copy changes and verification result, and show the diff for Nicholas's confirmation. After confirmation, commit using `content: <what changed>` and open a pull request. Never merge it. If Nicholas asked for a draft only, do not commit or open a pull request.

End with: `Docs impact: <files updated>` or `Docs impact: none, because <reason>`.
