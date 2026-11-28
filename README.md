# mikeogunmakin.github.io
My personal website showcasing research, projects, and insights in Applied AI and quantitative finance.

Built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme.

## Development

```sh
git clone --recurse-submodules https://github.com/mikeogunmakin/mikeogunmakin.github.io.git
cd mikeogunmakin.github.io
hugo server -D
```

New articles go in `content/mresearch/`:

```sh
hugo new mresearch/my-article.md
```

## Deployment

Pushing to `main` triggers a GitHub Actions workflow ([.github/workflows/hugo.yml](.github/workflows/hugo.yml)) that builds the site with Hugo and deploys it to GitHub Pages.
