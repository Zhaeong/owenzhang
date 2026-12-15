# owenzhang
Personal Webpage
https://zhaeong.github.io/owenzhang

## Expectations entries

Daily entries live in `expectations/` as dated `.txt` files (e.g. `2026-12-10.txt`).
No build step — `expectations.html` lists them by querying the GitHub API, and
`entry.html` loads the text for whichever entry you click. Just push a new `.txt`
file and it appears once GitHub Pages finishes deploying (usually a minute or two).

Notes:
- The repo must stay public (the API is called without a token).
- Opening the pages via file:// won't work (browsers block fetch there);
  test on https://zhaeong.github.io/owenzhang or serve the folder locally
  (e.g. `npx serve`).