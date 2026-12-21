# Update the CV and website

Open this repository in your coding agent and send one of these prompts. If the agent needs a pointer, prefix the prompt with “Follow `update.md`.”

| Prompt | Result |
| --- | --- |
| `\update-cv …` | Update the full CV and rebuild its PDF. |
| `\update-web …` | Update the website and the corresponding CV entries, then build both. |

For a publication, paste a DOI, a publisher link or the full citation. For an appointment, award or talk, give the role or title, institution or event, and date. Name the existing entry if you want to correct or replace it.

## Instructions for the agent

1. Read the entry and check the existing sources. For publications, search both lists by DOI and by title and authors. Verify the citation against the publisher or DOI record when available. Keep the author order and publication status. Ask for any missing fact needed to place the entry accurately.
2. Follow the routing below. Update an existing record in place. When a CV-only publication becomes public, move it into the shared list so the CV includes it once.
3. Run the relevant checks below. Report the updated files, the PDF path if built, and any unresolved facts. Keep changes local unless NAK asks to publish or push them. A push to `main` triggers the GitHub Pages deployment.

| Entry | `\update-cv` | `\update-web` |
| --- | --- | --- |
| New publication | Add it to `cv/publications.yaml`, creating the file with a YAML list if needed. | Add it to `data/publications.yaml`. The site reads this list directly and the CV generator includes it. |
| Appointment, education, grant, role or invited talk | Edit the relevant section of `cv/Doan_CV.tex`. | Edit `cv/Doan_CV.tex` and the relevant section of `data/cv.yaml`. |
| Teaching or supervision | Edit the relevant section of `cv/Doan_CV.tex`. | Edit `cv/Doan_CV.tex` and the corresponding entry in `data/teaching.yaml` or `data/group.yaml`. |
| Site copy or contact information | Update the full CV if it contains the information. | Edit the relevant page in `content/` or the site settings in `hugo.toml`. Update `cv/Doan_CV.tex` if the same information appears there. |

If `\update-cv` requests a correction to a publication already shared by both, ask whether to correct both before changing the shared record. A CV-only publication stays off the rendered website. A public Git repository still exposes committed CV source and generated bibliography files, so keep confidential entries and their generated output in a private checkout.

For publication records, follow the existing YAML format. Include `type`, `year`, `title`, `authors` and `venue`. Valid types are `journal`, `chapter`, `proceedings` and `other`. Add verified metadata such as `volume`, `pages`, `status` and a bare `doi` or a publisher `url`. Add research `themes` to public entries when relevant and set `selected` only when NAK asks to feature the work.

## Build and verify

From the repository root, regenerate the CV bibliography after changing either publication list. Leave `cv/publist.tex` to the generator.

```bash
python3 tools/make_publist.py
(cd cv && latexmk -norc -pdf -halt-on-error -outdir="$CV_BUILD_DIR" Doan_CV.tex)
```

Use a Python installation with PyYAML and set `CV_BUILD_DIR` to an existing absolute scratch directory. For `\update-web`, also build Hugo with `SITE_BUILD_DIR` and `HUGO_CACHE_DIR` set to the desired build and cache locations.

```bash
hugo --destination "$SITE_BUILD_DIR" --cacheDir "$HUGO_CACHE_DIR" --panicOnWarning
```

Check the updated entry in the CV PDF and, for `\update-web`, on the relevant rendered page. For `\update-cv`, check that the diff contains only CV sources and generated CV files. If you added a CV-only publication, confirm that the site still excludes it.
