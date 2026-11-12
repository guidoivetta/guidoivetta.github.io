# Guido Ivetta — Academic Website & Research Portfolio

Source repository for **[guidoivetta.github.io](https://guidoivetta.github.io/)**, the personal academic website of **Guido Ivetta** — Computer Science PhD Candidate and Agencia I+D+i Doctoral Fellow in the [Contextualized AI (C-AI) Research Group](https://contextualized-ai.github.io/) at **FaMAF, Universidad Nacional de Córdoba (UNC)**, Assistant Professor (*Profesor Asistente*) in Computer Science at FaMAF UNC, Technical Lead of the Artificial Intelligence Team at [Fundación Vía Libre](https://ia.vialibre.org.ar/), and Student Member of the **ACL Ethics Committee**.

---

## Quick Links

- **Live Website:** [https://guidoivetta.github.io/](https://guidoivetta.github.io/)
- **Publications:** [https://guidoivetta.github.io/publications/](https://guidoivetta.github.io/publications/)
- **Projects & Datasets:** [https://guidoivetta.github.io/portfolio/](https://guidoivetta.github.io/portfolio/)
- **Talks & Presentations:** [https://guidoivetta.github.io/talks/](https://guidoivetta.github.io/talks/)
- **Teaching & Academic Service:** [https://guidoivetta.github.io/teaching/](https://guidoivetta.github.io/teaching/)
- **Curriculum Vitae:** [Web Viewer](https://guidoivetta.github.io/cv/) · [English PDF](https://guidoivetta.github.io/cv/cv_en.pdf) · [Español PDF](https://guidoivetta.github.io/cv/cv_es.pdf)
- **LLM Context (`llms.txt`):** [`/llms.txt`](https://guidoivetta.github.io/llms.txt) · [`/llms-full.txt`](https://guidoivetta.github.io/llms-full.txt)

---

## Repository Structure

```text
├── _config.yml                 # Site-wide Jekyll configuration, author profile, and social links
├── _pages/                     # Main navigation pages
│   ├── about.md                # Homepage (/)
│   ├── publications.html       # Publications index (/publications/) + JSON-LD ItemList
│   ├── portfolio.html          # Research groups, tools & datasets (/portfolio/) + JSON-LD Dataset schema
│   ├── talks.html              # Invited talks, tutorials & presentations (/talks/)
│   ├── teaching.html           # University teaching, thesis advising & committees (/teaching/)
│   └── cv.md                   # Interactive bilingual PDF CV viewer (/cv/)
├── _publications/              # Individual publication pages (Markdown + YAML front matter)
├── _talks/                     # Individual talk entries
├── _teaching/                  # Teaching collection entries
├── _portfolio/                 # Portfolio collection entries
├── _includes/
│   ├── seo.html                # Schema.org JSON-LD graph, OpenGraph/Twitter Cards & Google Scholar citation_* tags
│   ├── author-profile.html     # Left sidebar author card with Schema.org/Person microdata
│   └── head/custom.html        # Favicons, llms.txt discovery links, and rel="me" identity verification
├── cv/                         # Bilingual LaTeX Curriculum Vitae
│   ├── cv_content.tex          # Single source of truth for English (\engtrue) and Spanish (\engfalse)
│   ├── cv_en.tex               # English wrapper -> compiles to cv_en.pdf
│   ├── cv_es.tex               # Spanish wrapper -> compiles to cv_es.pdf
│   ├── cv_en.pdf               # Compiled English CV served at /cv/cv_en.pdf
│   └── cv_es.pdf               # Compiled Spanish CV served at /cv/cv_es.pdf
├── scripts/
│   └── compile_cv.sh           # Compiles both cv_en.pdf and cv_es.pdf via Tectonic
├── llms.txt                    # Concise LLM/GEO summary generated dynamically from site collections
├── llms-full.txt               # Full LLM knowledge base generated dynamically from site collections
└── robots.txt                  # Search engine and AI crawler directives + Sitemap pointer
```

---

## Updating Content

### 1. Bilingual Curriculum Vitae (`cv/`)
Both the English and Spanish CVs are maintained in a single file (`cv/cv_content.tex`) using the `\lang{<English>}{<Spanish>}` macro. To recompile `cv/cv_en.pdf` and `cv/cv_es.pdf`:

```bash
./scripts/compile_cv.sh
```

### 2. Adding a Publication
Create a new Markdown file in `_publications/YYYY-MM-DD-slug.md` with the following front matter:

```yaml
---
title: "Paper Title"
collection: publications
category: conferences # conferences | manuscripts | workshops | preprints | theses
permalink: /publication/YYYY-MM-DD-slug
excerpt: "One-sentence summary of the paper."
date: YYYY-MM-DD
venue: "Proceedings of ..."
paperurl: "https://aclanthology.org/..."
citation: 'Author 1, Guido Ivetta, Author 3. (YYYY). &quot;Paper Title.&quot; <i>Venue</i>.'
---
```
Adding a file to `_publications/` automatically updates:
- `/publications/` (including its `Schema.org/ItemList` JSON-LD)
- Individual publication page with Highwire Press (`citation_*`) and Dublin Core (`DC.*`) meta tags for Google Scholar
- `/llms.txt`, `/llms-full.txt`, and `/sitemap.xml`

---

## Local Development

### Using Ruby / Bundler
```bash
bundle config set --local path 'vendor/bundle'
bundle install
bundle exec jekyll serve -l -H localhost
```
Then open `http://localhost:4000`.

### Using Docker
```bash
docker compose up
```

---

## License & Credits

Built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template (forked from [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/), MIT License). Content, publications, and biographical materials © Guido Ivetta.
