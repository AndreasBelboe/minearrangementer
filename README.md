# Mine arrangementer

Statisk nettside for GitHub Pages.

- `index.html` er den offentlige portfolioen.
- `admin.html` er administrasjonssiden (logg inn med GitHub-token).
- `arrangementer.json` er listen over arrangementer.
- `filer/` inneholder PDF- og MP3-filer.

## Oppsett
1. Opprett et repo og last opp alt i denne mappen til rotmappen.
2. Settings > Pages > Deploy from a branch > `main` / root.
3. Lag et fine-grained personal access token (Settings > Developer settings) kun for dette repoet, med Contents: Read and write.
4. Åpne `https://<bruker>.github.io/<repo>/admin.html` og logg inn med brukernavn, repo, gren og token.

Endringer blir commits i repoet. Nettsiden oppdateres etter ett til to minutter.
