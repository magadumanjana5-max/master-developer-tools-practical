# 🚀 Master Developer Tools

## Goal

This practical exercise introduces Chrome Developer Tools (DevTools) and other essential developer tools. Use them to inspect how a web application works, find and debug issues, analyze performance, and document your findings. The goal is to build the investigation skills used by professional software engineers—not just to write code.

## Areas to Explore

1. **Elements** — Inspect the page's HTML and DOM structure, and review its CSS styles. Make temporary changes in DevTools to see how styles affect the page. These changes are not automatically saved to the source files.
2. **Console** — Run JavaScript expressions and review errors, warnings, and logs. Use the file and line information in a message to locate its source.
3. **Sources** — Set breakpoints to pause code execution. Step through the code, inspect the Call Stack, and monitor values with Watch expressions.
4. **Network** — Inspect API and other network requests, including status codes, headers, payloads, responses, timing, and failures.
5. **Performance** — Record a performance trace and inspect rendering, CPU activity, long-running JavaScript, and potential performance bottlenecks.
6. **Memory** — Take heap snapshots and inspect memory usage. Check whether repeated actions leave unnecessary objects in memory, which may indicate a memory leak.
7. **Application** — Inspect cookies, sessions, Local Storage, Session Storage, IndexedDB, Service Workers, and cache. Note what data is stored and how it is used. Only change or clear data on a site you are permitted to test.
8. **Security** — Check HTTPS, certificates, and browser security warnings. Record only what you observe; do not share sensitive information.
9. **Lighthouse** — Run audits for Performance, Accessibility, Best Practices, and SEO. Record the scores and the recommendations.
10. **Other developer tools** — Use React Developer Tools to inspect the component tree, props, and state; Postman to test API requests; the VS Code Debugger to step through code; and Git tools to inspect changes, commits, and history.

## Practical Tasks

- Choose a publicly accessible website that you are permitted to inspect. Record its URL and the date of your test.
- Find and document at least one JavaScript error in the Console. If no error appears, say so—do not invent one.
- Analyze at least **5 API requests** in Network. For each, record the endpoint (without sensitive query values), method, status, timing, and result.
- Use a breakpoint in Sources to investigate an issue or follow how an action executes.
- Record a Performance trace and document at least one notable observation or bottleneck.
- Inspect cookies and browser storage in Application. Do not expose personal or authentication data in your notes or screenshots.
- Run a Lighthouse audit and record the results and key recommendations.
- Save relevant screenshots in `Screenshots/`.

## Expected Submission

- Which tools and DevTools panels did you explore?
- What did you learn?
- What issues or notable findings did you identify? If you found none, say so.
- How did you investigate or debug them?
- Push your notes and screenshots to the GitHub repository.

## Repository Contents

Each section's `README.md` explains the tool and provides steps and a template for recording findings. `Screenshots/README.md` explains how to name and store screenshots. After completing your investigation, replace the blank template fields with your actual results.

## File Guide

- [`README.md`](README.md) — Introduces the exercise, summarizes all topics, lists the practical tasks, and explains what to submit.
- [`Elements/README.md`](Elements/README.md) — Explains how to inspect HTML, the DOM, CSS, and responsive layouts.
- [`Console/README.md`](Console/README.md) — Guides you through checking JavaScript errors, warnings, logs, and stack traces.
- [`Sources/README.md`](Sources/README.md) — Explains breakpoints, stepping through code, the Call Stack, and variable inspection.
- [`Network/README.md`](Network/README.md) — Provides instructions and a table for documenting at least five API requests.
- [`Performance/README.md`](Performance/README.md) — Explains how to record and review a performance trace and document bottlenecks.
- [`Memory/README.md`](Memory/README.md) — Covers heap snapshots and how to investigate possible memory leaks.
- [`Application/README.md`](Application/README.md) — Guides inspection of cookies, browser storage, Service Workers, and cache.
- [`Security/README.md`](Security/README.md) — Covers HTTPS, certificate status, and browser security warnings.
- [`Lighthouse/README.md`](Lighthouse/README.md) — Explains how to run Lighthouse audits and record scores and recommendations.
- [`Other-Tools/README.md`](Other-Tools/README.md) — Summarizes React Developer Tools, Postman, the VS Code Debugger, and Git tools.
- [`Screenshots/README.md`](Screenshots/README.md) — Suggests screenshot filenames and gives a privacy checklist before committing images.

> **Privacy:** Do not add API tokens, passwords, session identifiers, personal information, or private user data to this repository. Hide sensitive information before sharing screenshots.

## Folder Structure

```text
master-developer-tools-practical/
├── README.md
├── Elements/
├── Console/
├── Sources/
├── Network/
├── Performance/
├── Memory/
├── Application/
├── Security/
├── Lighthouse/
├── Other-Tools/
└── Screenshots/
```
