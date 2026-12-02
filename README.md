# QA Toolkit

**Project status:** **In Progress** · **Activity:** Paused

I put this toolkit together in July 2026 to learn how to plan and document manual QA tests. In November 2026 I added checklists for data migrations, for my Practice Data Migration project.

After the Website 2.5 redesign, I ran the smoke and regression checklists on my portfolio website. They found two accessibility bugs: no visible keyboard focus, and a current page menu link that failed WCAG AA contrast. Both are fixed and retested. I wrote a bug report for each, and I logged them in ServiceNow as one practice incident (INC0010002) and marked it resolved. See the [test run](Test-Runs/Portfolio-Website-2.5/).

The data migration checklists haven't been run yet.

## What's Included

| Folder | File | Use it to |
|---|---|---|
| [Templates](Templates/) | [Test-Plan.md](Templates/Test-Plan.md) | Decide what to test, what to skip, and when testing is done |
| | [Test-Case.md](Templates/Test-Case.md) | Write step-by-step checks with expected results |
| | [Exploratory-Session.md](Templates/Exploratory-Session.md) | Record a time-boxed, unscripted testing session |
| | [Test-Execution-Log.md](Templates/Test-Execution-Log.md) | Record test case runs and retests |
| | [Bug-Report.md](Templates/Bug-Report.md) | Describe a bug so someone else can reproduce it |
| | [Test-Summary-Report.md](Templates/Test-Summary-Report.md) | Total the results and give a ready / not ready call |
| [Checklists](Checklists/) | [Website-Smoke-Test.md](Checklists/Website-Smoke-Test.md) | Run 16 quick checks after a deployment or small change |
| | [Website-Regression-Test.md](Checklists/Website-Regression-Test.md) | Run 33 checks after a redesign or update, including accessibility and WordPress |
| | [Data-Migration-Smoke-Test.md](Checklists/Data-Migration-Smoke-Test.md) | Run 12 quick checks after every data load, before anyone relies on it |
| | [Data-Migration-Validation.md](Checklists/Data-Migration-Validation.md) | Run 32 checks on mapping, formats, duplicates, relationships, and reconciliation before sign-off |
| [Test-Runs](Test-Runs/) | [Portfolio-Website-2.5](Test-Runs/Portfolio-Website-2.5/) | See the results and bugs from my first real test run |
| [Reference](Reference/) | [Testing-Types.md](Reference/Testing-Types.md) | Choose testing types and test design techniques |
| | [Severity-vs-Priority.md](Reference/Severity-vs-Priority.md) | Rate how bad a bug is and how soon to fix it |
| | [Bug-Report-Examples.md](Reference/Bug-Report-Examples.md) | Compare a weak and a strong bug report |
| | [Free-Tools.md](Reference/Free-Tools.md) | Find free tools for links, accessibility, performance, and data checks |

Everything is plain Markdown. It reads well on GitHub and opens in any text editor.

## Quick Start

**Next step:** Keep practicing with the checklists and add more tests over time.

## AI Transparency

This is an **AI-led** project. I set the goal, scope, and structure, and I review the changes. AI drafted the templates, checklists, and reference notes and helped revise them. I ran the website test myself; AI helped fix the bugs it found. Review each file and adapt it to your project before you rely on it.

## Contributing

Suggestions are welcome. Open an issue describing the change and why it would help.

## License

[MIT](LICENSE). You can use, copy, and change these files for any purpose, including commercial work.
