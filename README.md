# Zhao Wang's Academic Homepage

This repository deploys an al-folio academic homepage through GitHub Actions.

It keeps only your personal configuration in this repository. During deployment,
the workflow clones the upstream al-folio template, applies files from
`overrides/`, builds the site, and publishes the result to the `gh-pages` branch.

Upstream template:

https://github.com/alshedivat/al-folio

## Files to Edit

- `overrides/_config_user.yml`: name, URL, social links, site options.
- `overrides/_pages/about.md`: homepage biography.
- `overrides/_data/cv.yml`: CV content.
- `overrides/_data/repositories.yml`: GitHub profile and repositories.
- `overrides/_projects/*.md`: project cards.
- `overrides/_news/*.md`: homepage news items.

## Deploy

Create a public GitHub repository named:

```text
Excelius-Wang.github.io
```

Then push this folder to that repository. In GitHub:

1. Open `Settings -> Actions -> General`.
2. Make sure GitHub Actions can run and can write to the repository.
3. Open `Settings -> Pages`.
4. Set source to `Deploy from a branch`.
5. Select the `gh-pages` branch and `/root`.
6. Push to `main`, or manually run the `Deploy al-folio site` workflow.
7. Visit `https://Excelius-Wang.github.io`.

## Notes

The Publications and Blog pages are hidden for now. Add them back after you have
a preprint, paper, technical report, or notes worth showing publicly.
