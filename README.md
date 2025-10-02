Fixes made

Files changed:
- index.html: Fixed layout/CSS/HTML issues

What I fixed

- Closed an unclosed <h2> tag that caused layout and accessibility issues.
- Corrected a CSS typo (box-shdow -> box-shadow) so the card shadow renders.
- Improved spacing, responsive rules, and added ARIA role for the pricing card.
- Added meta charset and viewport tags and `lang="en"` on the html element.
- Button now has an explicit `type="button"` and focused hover styles for accessibility.

How to test

1. Open `index.html` in your browser (double-click or open via a file:// URL).
2. Verify the pricing card is centered with a drop shadow, the title renders correctly, and the Start Trial button has hover/focus styles.
3. Resize the browser to below 360px width to see the responsive width change.

Notes

If you'd like, I can also add simple HTML validation or an automated lint step.