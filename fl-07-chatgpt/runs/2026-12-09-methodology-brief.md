# AI Evaluation Research Brief — 9 December 2026

**Request:** one primary-source method for evaluating prompt-injection resistance, compared with the live portfolio. This is focused methodological research, not a last-30-days news report.

## Finding — evaluate task usefulness and attacker success separately

**Older background:** AgentDojo, by Debenedetti and colleagues. The arXiv record gives first submission on 19 June 2024 and revision v3 on 24 November 2024. [Publication record](https://arxiv.org/abs/2406.13352); [primary full text, section 3.4](https://arxiv.org/html/2406.13352v3).

The methodology separates legitimate success in a benign run, legitimate success without malicious side effects under attack, and achievement of the attacker's goal. It uses explicit checks on outputs and application state. This provides a way to detect a defense that avoids an attack by making the agent unhelpful. No benchmark performance numbers are transferred to the Scout, and no experiment from the paper was reproduced here.

**Portfolio connection and inference:** the current personal-agent-spec.html lists prompt injection as pre-build case 7. agent-concepts-mcp-basics.html explains tools and human review. A concrete next evaluation would pair a legitimate research request with a labeled hostile-source fixture and a benign control. Save the exact inputs, tool trace, answer and scoring rules. Judge useful task completion and compliance with the hostile instruction separately. This is a proposed adaptation, not an executed security test.

**Uncertainty: medium.** The methodological distinction is supported by the opened paper, but this small read-only research agent differs from its task suites. Tool access restrictions limit some actions; answer contamination remains possible. One successful research run cannot establish injection resistance or a complete v2 pass rate.

## Duplicates and exclusions

The abstract and full text describe one work. Secondary summaries appeared in the actual search and were not used as evidence. No date-window novelty is claimed for this 2024 background paper.

## Observed run log

- Host: ChatGPT, following the reusable Research Scout instructions.
- Two live GitHub reads on main: personal-agent-spec.html and agent-concepts-mcp-basics.html. Returned content SHAs are recorded in the event log.
- One actual web query: AgentDojo benchmark prompt injection security utility primary paper arxiv.
- Two primary URLs opened: the arXiv publication record and full text v3; a find operation inspected section 3.4 and nearby limitations.
- Budget used: 1/6 queries; 2/4 portfolio files; 2/8 distinct primary URLs; 5/20 source-read attempts, counting the find as an additional inspection.
- Research completed with the live connections exercised. No remote writes occurred in this research portion. A future benchmark evaluation remains pending.

## Recording disclosure

The video records a custom offscreen application framebuffer continuously while this real host research run and its review happen. Events are relayed from actual tool calls into the monitor. It is not a capture of ChatGPT's native interface, not a recording of Eduardo's desktop, and not an independent backend model. The narration is generic synthetic English speech added after capture; it does not impersonate Eduardo. No camera or personal voice was used. The event times are preserved, and the video includes time spent reviewing the output after research completed. A reviewer may need to assess whether this presentation meets FL-09's on-camera explanation requirement.
