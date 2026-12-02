# Test run: portfolio website (Website 2.5)

This is the first time I used the toolkit on a real site. I ran the smoke and regression checklists on my portfolio website, [paulmatasovsky.com](https://paulmatasovsky.com), after the Website 2.5 redesign.

- **Site:** paulmatasovsky.com (WordPress with Divi 5)
- **Run date:** CONFIRM: run date
- **Tester:** Paul Matasovsky
- **Checklists:** [Website-Smoke-Test.md](../../Checklists/Website-Smoke-Test.md) and [Website-Regression-Test.md](../../Checklists/Website-Regression-Test.md)

## Bugs found

| Bug | Checklist items | What I saw | Status |
|---|---|---|---|
| No visible keyboard focus | SMK-11, SMK-12, REG-19, REG-20 | Pressing Tab moved focus in the right order, but nothing showed where it was. Divi's stylesheet removes the focus outline (`:focus { outline: 0; }`) and the site added no replacement. At phone width, the menu button could not be reached or opened with the keyboard. | Fixed, ticket being logged |
| Current page link fails contrast | SMK-13, REG-21 | The menu link for the current page was white (#FFFFFF) on the cream background (#FAF8F5), a contrast of 1.06:1. WCAG AA needs 4.5:1, so the link was effectively invisible. | Fixed, ticket being logged |

## Fixes

- Links, buttons and form fields now show a 3px navy focus ring (8.6:1 on the page background), with a light ring on the dark footer.
- The phone menu button can be reached with Tab and opened with Enter or Space.
- The current page link is accent red (#A8502B, 5.15:1) with an underline, so it doesn't rely on color alone. In the dark phone menu it is white and underlined.
- Hidden author and category links on blog posts were removed. They were invisible but still took keyboard focus.

The fixes were retested at desktop (1280px) and phone (375px) widths.

## Tickets

I wrote a bug report for each bug and I'm logging them as practice tickets in ServiceNow. I'll mark them closed once they are logged.

## AI transparency

I ran the checklists and wrote the bug reports. AI helped find the cause of each bug, made the fixes in WordPress with my approval, retested them, and drafted this summary.
