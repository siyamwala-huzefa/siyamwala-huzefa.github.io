# Huzefa Siyamwala’s website

This directory contains the al-folio v1.2 source for the new site. The existing Beautiful Jekyll source lives at the repository root.

## Writing

Create a Markdown file in `_posts/` with a name such as `2027-01-10-measuring-batch-latency.md`. Copy the front matter from the first article and change the title, date, description, and tags. The blog and homepage lists update together.

For unpublished work, put the file in `_drafts/` without a date prefix and preview it with `bundle exec jekyll serve --drafts`. The repository is public, so a committed draft is readable on GitHub.

Edit `_pages/about.md` for your bio, `_data/socials.yml` for contact links, and `_bibliography/papers.bib` for papers. Each case study gets a Markdown file in `_projects/`. The profile image is `assets/img/huzefa.jpg`; the existing résumé keeps its original public path in `pdf/`.

## Preview

With Ruby 3.3 and Bundler 4.0.6 installed, run these commands from this directory.

```sh
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000/>. The repository’s al-folio workflow also builds the site and uploads a preview archive for pull requests.

## Launch

After review, merge the changes into `master`, select **Settings → Pages → Source → GitHub Actions**, and run **Actions → al-folio site → Run workflow** on `master`. Later edits to this directory on `master` trigger a rebuild.

For the custom domain, verify ownership in your GitHub account, then add `huzefa.ai` in the repository’s Pages settings before updating the web records at your DNS provider. When the domain is connected, set `url: https://huzefa.ai` in `_config.yml`. [GitHub’s custom-domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
