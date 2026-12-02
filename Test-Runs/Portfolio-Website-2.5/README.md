# Test run: portfolio website (Website 2.5)

This is the first time I used the toolkit on a real site. On December 1, 2026, I ran the smoke and regression checklists on my portfolio website, [paulmatasovsky.com](https://paulmatasovsky.com), after the Website 2.5 redesign.

- **Site:** paulmatasovsky.com (WordPress with Divi 5), production
- **Tester:** Paul Matasovsky
- **Browsers / devices:** Chrome and Firefox on a Windows 11 laptop, iPhone

The completed checklists and bug reports are in my portfolio website repository, under [QA_Audits](https://github.com/PaulMatasovsky/paul-portfolio-website/tree/main/Projects/QA_Audits).

## Results

| Checklist | Checks | Pass | Fail | N/A | Completed checklist |
|---|---|---|---|---|---|
| [Website-Smoke-Test.md](../../Checklists/Website-Smoke-Test.md) | 16 | 15 | 1 | 0 | [Smoke_Test.md](https://github.com/PaulMatasovsky/paul-portfolio-website/blob/main/Projects/QA_Audits/Portfolio_Site/Smoke_Test.md) |
| [Website-Regression-Test.md](../../Checklists/Website-Regression-Test.md) | 33 | 26 | 2 | 5 | [Regression_Test.md](https://github.com/PaulMatasovsky/paul-portfolio-website/blob/main/Projects/QA_Audits/Portfolio_Site/Regression_Test.md) |

The N/A items are site search and sign-in checks (the site has neither), and the signed-out cache check.

## Bugs found

| Bug | Found by | Severity / priority | Problem | Status |
|---|---|---|---|---|
| [BUG-001](https://github.com/PaulMatasovsky/paul-portfolio-website/blob/main/Projects/QA_Audits/Portfolio_Site/Bugs/BUG-001.md) | SMK-12, REG-20 | Low / P4 | No visible focus outline. Tabbing moved through the links, but nothing on the page showed which one was selected. | Fixed, ServiceNow ticket being logged |
| [BUG-002](https://github.com/PaulMatasovsky/paul-portfolio-website/blob/main/Projects/QA_Audits/Portfolio_Site/Bugs/BUG-002.md) | REG-21 | High / P1 | The current page link in the menu was white on the cream background (1.06:1). WCAG AA needs 4.5:1. | Fixed, ServiceNow ticket being logged |

## Fixes

- Links, buttons and form fields now show a 3px navy focus ring (8.6:1 on the page background), with a light ring on the dark footer.
- The current page link is accent red (#A8502B, 5.15:1) with an underline, so it doesn't rely on color alone. In the dark phone menu it is white and underlined.
- While fixing BUG-001, AI found two related problems: the phone menu button couldn't be opened with the keyboard, and hidden author and category links on blog posts still took keyboard focus. Both are fixed.

The fixes were retested at desktop (1280px) and phone (375px) widths.

## Tickets

I'm logging both bugs as practice tickets in ServiceNow. I'll mark them closed once they are logged.

## AI transparency

I ran the checklists and wrote the bug reports. AI found the cause of each bug, made the fixes in WordPress with my approval, retested them, and drafted this summary.
