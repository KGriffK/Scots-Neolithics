# Scottish Society of Neolithic Tombsters

Static site built with Eleventy, hosted on GitHub Pages, edited through Pages CMS.

## First-time setup

1. In this folder run `npm install`. This creates `package-lock.json`. Commit it, because the deploy uses `npm ci`.
2. Create a GitHub repo, push this folder to the `main` branch.
3. Repo Settings > Pages > Source: **GitHub Actions**.
4. Go to https://pagescms.org, sign in with GitHub, and open the repo.
5. Add editors as collaborators on the repo (write access). They sign in to Pages CMS with their GitHub account.

## Posting

In Pages CMS choose Posts > Add. Fill in title, date, optional link and text, then save. The commit triggers a rebuild and the post appears in about a minute.

## Local preview

`npm start`

## Keeping it low maintenance

- Eleventy is pinned to an exact version and the lockfile is committed, so builds do not change on their own.
- There is no server or database. If the build ever breaks after a GitHub Actions or Node change, update the versions in `.github/workflows/deploy.yml`.
- With a custom domain, change `PATH_PREFIX` in the workflow to `/`.
