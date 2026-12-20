# ffapd1989: GitHub profile README

`README.md` is what github.com/ffapd1989 shows above the repositories. Nothing else here is published.

- Every line is in English, then in pt-BR in italics.
- The text is Felipe's: the hero lines and project summaries come from devensor.dev (`src/lib/i18n.ts` and
  `src/content/projects/*/` in `C:\SRVDRU\site pessoal`). When a summary changes on the site, change it here, and
  new wording goes to Felipe before it is pushed.
- The banner is hotlinked from `https://devensor.dev/og.png`, so it follows the site's hero without a copy here.
- The project table lists his own public repositories that have a page on devensor.dev; forks stay out.
- Check the rendering before pushing: `gh api markdown -f mode=markdown -F text=@README.md` gives the HTML GitHub
  shows for a README.
