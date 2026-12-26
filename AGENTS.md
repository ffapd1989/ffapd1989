# ffapd1989: GitHub profile README

`README.md` is what github.com/ffapd1989 shows above the repositories. Nothing else here is published.

- Every line is in English, then in pt-BR in italics.
- The text is Felipe's: the hero lines and project summaries come from devensor.dev (`src/lib/i18n.ts` and
  `src/content/projects/*/` in `C:\SRVDRU\site pessoal`). When a summary changes on the site, change it here, and
  new wording goes to Felipe before it is pushed.
- The banner is a local copy, one per GitHub theme (`assets/banner-*.jpg`): when the site's hero changes, it does not
  follow by itself.
- "Misc apps" lists his own public repositories that have a page on devensor.dev; forks stay out.
- Work for the Public Defender's Office has no repository here: each project links to its official page, when it has
  one, and to its page on devensor.dev (`/en/projects/<slug>/` in the English block, `/projetos/<slug>/` in the pt-BR).
- The index in "About me" links to `#user-content-<heading slug>`: on the profile page GitHub does not scroll to the bare
  slug. A renamed heading needs its index link changed too.
- Check the rendering before pushing: `gh api markdown -f mode=markdown -F text=@README.md` gives the HTML GitHub
  shows for a README.
