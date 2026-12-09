# holen-zhang.github.io

Personal website, built with Jekyll and deployed by GitHub Actions on every push to `main`.

## Where to edit things

| What | File |
| --- | --- |
| "About me" text | `index.md` |
| Name, title, email, profile links, research interests, header photo and its caption | `_data/profile.yml` |
| Publications (newest first, your name is bolded automatically) | `_data/publications.yml` |
| Program committees, reviewing and organizing | `_data/service.yml` |
| Teaching | `_data/teaching.yml` |
| Awards | `_data/awards.yml` |
| Page layout / styles | `_layouts/home.html`, `assets/css/site.css` |

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```
