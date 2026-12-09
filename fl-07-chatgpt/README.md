# FL-07 — AI Evaluation Research Scout in ChatGPT

> **9 December recording update:** a new 4:07 demonstration of an actual ChatGPT research run was produced using an isolated live event monitor and generic synthetic narration. The unlisted video is supplied through the portal. No personal desktop, voice or human camera image was recorded. [Production details and reviewer limitations](../capstone/DEMO_RECORDING.md). Earlier pending-recording statements below describe the prior state; this alternative's acceptance remains for the reviewer.

This is the primary FL-07 implementation following the decision on 8 October 2026 to use GPT inside ChatGPT. It preserves the FL-06 job: research current AI evaluation/quality developments, read the live portfolio, compare the evidence with existing artifacts, and return a concise brief.

## Run it

Open the installed [AI Evaluation Research Scout](https://chatgpt.com/skills?skill_id=6ac7dbb6b60081918ebcabad3723a102) or select it from your available ChatGPT skills, then send:

> Prepare a brief on developments in agent evaluation and reliability over the past 30 days. Use primary sources, compare them with my GitHub portfolio, and include uncertainty and an observed run log.

Portuguese example:

> Prepare um relatório sobre desenvolvimentos em avaliação de agentes e confiabilidade nos últimos 30 dias. Use fontes primárias, compare com meu portfólio no GitHub e inclua incertezas e o registro das consultas.

Use the tools available in your ChatGPT session: web search/page reading and read-only public GitHub access. The workflow itself does not require a Gemini or OpenAI API key. A skill supplies instructions; it does not independently provide missing tools or install a weekly schedule.

If the skill is unavailable in your session, use [INSTRUCTIONS.md](INSTRUCTIONS.md) as the complete instruction set in a ChatGPT chat with web search and public page reading, then send the same request. Tool availability and skill selection should be checked in the actual recording session.

## Live connections

- Public GitHub: `Eseixas89/ai-evaluation-portfolio`.
- Web search and opened primary-source pages.

Repository context is read at runtime. The four preferred files are `personal-agent-spec.html`, `automation-workflow-v2.html`, `stack-rationale.html`, and `agent-concepts-mcp-basics.html`.

## Reviewable artifacts

- [INSTRUCTIONS.md](INSTRUCTIONS.md): the reusable workflow.
- [BUILD_LOG.md](BUILD_LOG.md): decisions and actual iterations.
- [EVAL_RESULTS.md](EVAL_RESULTS.md): observed checks and remaining evaluations.
- [DEMO.md](DEMO.md): prompt, recording steps, and submission notes.
- `runs/`: actual research output and its observed run log.

The Python/Gemini implementation in `../fl-07-agent` remains an earlier alternative. Its local tests do not validate this ChatGPT workflow.

## Relationship to FL-06

FL-06 originally chose a ChatGPT-based surface. This implementation uses a reusable ChatGPT skill instead of a separately configured Custom GPT. The task, live sources, read-only scope, manual invocation, evidence rules, and human review boundary are preserved. The packaging choice is documented; this is not a job change.

The raw request-to-result screen recording is still a separate deliverable. A saved report is evidence of a run, not the required video.

## FL-09 reproducible setup — updated 9 December 2026

1. Sign in to ChatGPT using your own account. Use a session where web research and a GitHub reader are available. This project supplies instructions, not paid-plan entitlement or missing tools.
2. Open the installed skill above, or paste all of INSTRUCTIONS.md into a new chat before sending your research request.
3. Ask the session to discover its GitHub reader and read personal-agent-spec.html from the public repository. Check that actual file content is returned. Merely repeating the URL is not a connection check.
4. Ask it to search for a primary source and open the result. If either required connection is missing, stop and report the missing capability; do not claim the workflow ran.
5. Send one of the usage examples. Review the actual output, source dates, uncertainty and observed run log. Save the report using the host's file tools if an export is needed. Never include passwords or API keys in the prompt.

## Architecture

```mermaid
flowchart TD
    U["User request and date window"] --> C["ChatGPT and reusable instructions"]
    C --> G["Read-only public GitHub context"]
    C --> W["Web search and opened primary sources"]
    G --> B["Brief, uncertainty and observed log"]
    W --> B
    B --> H["Human source review"]
```

The host selects and executes tools; there is no standalone backend or scheduler in the Scout. Instruction budgets are not enforced by separate code.

## Evaluation and limitations

EVAL_RESULTS.md records the historical 8 October run and seven behavioral cases. Four portfolio reads and two sourced findings were observed. Controlled conflicting-source, quiet-window and prompt-injection evaluations remain pending. There is no verified full v2 pass rate; do not substitute Python tests or website checks for ChatGPT evaluations. Host model/tool changes can change behavior, and source availability or prompt injection can affect reliability. Research findings require human review. Manual invocation remains the MVP.

The FL-07 portal submission later referenced a roughly four-minute recording, but that Drive URL returned “file does not exist” on 9 December and the owner confirmed no replacement link. A new real recording is required. The earlier pending-video text above describes the original build state.

## AI involvement

ChatGPT/Codex assisted with workflow instructions, documentation, research execution and repository packaging. Eduardo supplied the task context and chose the ChatGPT implementation. Historical observations are identified separately from newly written documentation and untested cases.
