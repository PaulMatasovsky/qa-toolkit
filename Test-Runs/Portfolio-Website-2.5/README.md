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
| [BUG-001](https://github.com/PaulMatasovsky/paul-portfolio-website/blob/main/Projects/QA_Audits/Portfolio_Site/Bugs/BUG-001.md) | SMK-12, REG-20 | Low / P4 | No visible focus outline. Tabbing moved through the links, but nothing on the page showed which one was selected. | Fixed and retested, INC0010002 resolved |
| [BUG-002](https://github.com/PaulMatasovsky/paul-portfolio-website/blob/main/Projects/QA_Audits/Portfolio_Site/Bugs/BUG-002.md) | REG-21 | High / P1 | The current page link in the menu was white on the cream background (1.06:1). WCAG AA needs 4.5:1. | Fixed and retested, INC0010002 resolved |

## Fixes

- Links, buttons and form fields now show a 3px navy focus ring (8.6:1 on the page background), with a light ring on the dark footer.
- The current page link is accent red (#A8502B, 5.15:1) with an underline, so it doesn't rely on color alone. In the dark phone menu it is white and underlined.
- While fixing BUG-001, AI found two related problems: the phone menu button couldn't be opened with the keyboard, and hidden author and category links on blog posts still took keyboard focus. Both are fixed.

The fixes were retested at desktop (1280px) and phone (375px) widths on December 2, 2026. Both bugs pass.

## Follow-up accessibility check

After the fixes, AI checked every page against WCAG 2.2 AA at desktop and phone (320px) widths. It covered keyboard access and focus, landmarks and headings, alt text, link and button names, form labels and errors, text and non-text contrast, reflow and zoom, text spacing, motion, page language, page titles and target size. Text contrast, reflow at 320px, text spacing, motion, page language, page titles, target size and keyboard access passed. The check found and fixed a few more problems:

- Phone browsers couldn't pinch to zoom, because the theme's viewport tag turned zoom off.
- There was no "Skip to main content" link and no main landmark.
- The contact form showed only placeholder text as labels, its field borders were too faint (1.27:1), the name and email fields didn't tell the browser what they were for, and error messages weren't announced to screen readers.

This was a self-check with a browser and code, not a screen reader test or an outside audit, so it doesn't certify that the site is ADA or WCAG compliant.

## Tickets

I logged both bugs in ServiceNow as one practice incident, INC0010002, because together they kept the site from passing the accessibility checks in the smoke and regression tests. The incident is resolved.

## AI transparency

I ran the checklists and wrote the bug reports. AI found the cause of each bug, made the fixes in WordPress with my approval, retested them, and drafted this summary.
