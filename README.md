# Website and CV of N. A. K. Doan

Personal academic website, built with [Hugo](https://gohugo.io) and deployed to GitHub Pages by the workflow in `.github/workflows/deploy.yml` on every push to `main`.

## Layout

| Path | Content |
| --- | --- |
| `content/` | Page text in Markdown (home, research, consultancy, contact, and the intros of the other pages) |
| `data/publications.yaml` | Publication list, the single source for the website and the CV |
| `data/group.yaml` | PhD candidates and alumni, MSc and BSc alumni |
| `data/teaching.yaml` | Courses, invited lectures and schools |
| `data/cv.yaml` | Short CV on the home page, and invited talks |
| `layouts/`, `static/css/` | Templates and style (no external theme) |
| `static/img/`, `static/media/` | Portrait and research animations |
| `cv/`, `tools/make_publist.py` | LaTeX source of the CV and the script that generates its publication list from the shared and CV-only entries |

## Common updates

See [update.md](update.md) for the agent commands and the build checks for changes to the CV and website.

## Local preview

```bash
hugo server
```

then open http://localhost:1313.

## First deployment

1. Transfer this repository, `ndoan-icl.github.io`, to the `ndoan-icl` account (Settings → General → Transfer ownership), and accept the transfer from the email GitHub sends.
2. Make the repository public (Settings → General → Danger Zone → Change visibility). On a free account, GitHub Pages needs a public repository.
3. Open Settings → Pages and set Source to **GitHub Actions**.
4. Push to `main`, or rerun the latest "Deploy site to GitHub Pages" workflow. The site is then live at https://ndoan-icl.github.io.

If the address changes, update `baseURL` in `hugo.toml` and `\website` in `cv/Doan_CV.tex`. For a custom domain, add it under Settings → Pages and point a DNS `CNAME` record to `ndoan-icl.github.io`.
