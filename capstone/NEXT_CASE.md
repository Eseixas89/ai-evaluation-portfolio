# Send the Link — portfolio continuation plan

**Eduardo Seixas · General AI Fluency capstone · 9 December 2026**

## Where the next case goes

Repository: https://github.com/Eseixas89/ai-evaluation-portfolio

The next case will be added to **index.html**, inside **section#work > div.projects**, immediately after **article#case-research-scout**. Reuse an existing article.project card and the same three-part structure: **Problem → My role → Result**. Supporting evidence goes in a new **case-studies/research-scout-reliability/** directory. The current Scout's instructions, build log and historical run remain in **fl-07-chatgpt/**.

## Named next piece

**Research Scout reliability evaluation: planned cases versus observed behavior.**

This extends the existing Research Scout rather than inventing a new product. Its question is whether the agent handles duplicate coverage, unsupported evidence, conflicting sources, a quiet research window and embedded hostile instructions. The existing normal research run is historical evidence, not proof that these cases pass.

A small first update can cover one controlled case. Label fixtures explicitly, save the exact prompt and output, record the tool/source trace and rubric, and report the observed result even when it fails. Expand coverage only as real tests are run. No completion date or successful result is asserted here.

## Exact update steps

1. Read the current README, SITE_GUIDE_PT.md and fl-07-chatgpt/ instructions, build log and evaluation observations before changing the site.
2. Create case-studies/research-scout-reliability/README.md. Record date, implementation version, research/tool settings and the case actually exercised. Store sanitized evidence beside it.
3. Write the three beats: **Problem:** planned evaluations are not observations. **My role:** select a reproducible case, run it with AI assistance, inspect the trace and compare it with an explicit rubric. **Result:** report only the actual outcome, with links to evidence and remaining gaps.
4. Copy an existing article.project in index.html, give it a unique ID such as case-scout-reliability, and place it after case-research-scout. Link the detailed case and evidence. Do not publish invented counts, reliability percentages or time savings.
5. Preview from the repository root with python -m http.server 8000. Open the homepage, follow the new links, check phone-width layout and keyboard navigation, and review the English for clarity.
6. Commit the source and evidence. Publishing on main uses the existing Pages workflow; verify deployment and the live card afterward. If only partial evidence is ready, say so.

## Real reminder set

At the owner's request (“tomorrow afternoon”), a one-time ChatGPT reminder was created successfully on **9 December 2026**.

- Title: **Atualizar caso Research Scout**
- Scheduled date: **10 December 2026**
- Approximate local time: **15:00, America/Sao_Paulo**
- Timing: **flexible afternoon schedule**
- State returned at creation: **enabled; active**
- Action: remind Eduardo to prepare and add this case using this note and real evidence.

[Sanitized scheduling receipt](REMINDER_RECEIPT.json). This is a record of the created reminder, not a claim that it has already run. The actual task is visible to the owner in ChatGPT; it does not grant reviewers access to the owner's account.

## Preserved build context

The active implementation uses **ChatGPT**, not a Claude Project. The equivalent reusable context is preserved in versioned files:

- [Scout setup and preflight](../fl-07-chatgpt/README.md)
- [Complete reusable instructions](../fl-07-chatgpt/INSTRUCTIONS.md)
- [Build decisions and iteration](../fl-07-chatgpt/BUILD_LOG.md)
- [Observed evaluations and gaps](../fl-07-chatgpt/EVAL_RESULTS.md)
- [Historical research output](../fl-07-chatgpt/runs/2026-10-08-research-brief.md)
- [Site maintenance guide](../SITE_GUIDE_PT.md)
- [Stack rationale](../stack-rationale.html)

A future ChatGPT session can read these files before editing, so it does not depend on remembering this conversation. No Claude Project is claimed to exist. This platform adaptation is disclosed for the reviewer's judgment.

## AI disclosure

ChatGPT/Codex assisted with this maintenance plan, documentation corrections and repository update. Eduardo selected the reminder timing. The plan is future work; it does not claim that the proposed case, FL-09 replacement video or FlyRank review is complete.
