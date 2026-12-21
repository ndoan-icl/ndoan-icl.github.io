# Website and CV of N. A. K. Doan

Personal academic website, built with [Hugo](https://gohugo.io) and deployed to GitHub Pages by the workflow in `.github/workflows/deploy.yml` on every push to `main`.

## Layout

| Path | Content |
| --- | --- |
| `content/` | Page text in Markdown (home, research, contact, and the intros of the other pages) |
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

1. On the `ndoan-icl` account, create a GitHub repository named `ndoan-icl.github.io`. The site will live at https://ndoan-icl.github.io.
2. Push this folder to the `main` branch.
3. In the repository, open Settings → Pages and set Source to **GitHub Actions**.
4. If the address changes, update `baseURL` in `hugo.toml` and `\website` in `cv/Doan_CV.tex`.

For a custom domain, add it under Settings → Pages and point a DNS `CNAME` record to `ndoan-icl.github.io`.
