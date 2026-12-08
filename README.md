# PerlFoundry Website

This repository contains the source for [PerlFoundry.org](https://perlfoundry.org/), the public website of the PerlFoundry initiative.

PerlFoundry is an open, community-driven effort to improve AI-generated Perl through software quality assessment, responsibly sourced training data, model development, and reproducible evaluation.

## Local Development

The website is built with [Hugo](https://gohugo.io/). Install Hugo (version 0.158.0 or later recommended), then clone this repository:

```sh
git clone https://github.com/PerlFoundry/perlfoundry.org-website.git
cd perlfoundry.org-website
hugo server
```

Visit `http://localhost:1313/` to preview the site locally. Hugo automatically rebuilds the site as files change.

To generate the static website for deployment:

```sh
hugo --cleanDestinationDir
```

The generated website will be in `public/`.

## Repository Structure

- `content/` — Website content in Markdown.
- `layouts/` — Hugo templates and shared page layouts.
- `static/` — Stylesheets, images, and other static assets.
- `hugo.toml` — Site configuration and navigation.

## Contributing

Corrections, documentation improvements, accessibility enhancements, and other website contributions are welcome. Open an issue to discuss substantial changes, or submit a pull request with your proposed improvements.

For the broader PerlFoundry initiative and its associated projects, visit the [PerlFoundry GitHub organization](https://github.com/PerlFoundry).

## Licensing

- Website source code, Hugo templates, stylesheets, and
  supporting scripts are licensed under the
  [MIT License](LICENSE).
- Original written content and documentation are licensed
  under the [Creative Commons Attribution 4.0 International
  License](LICENSE-CONTENT).
- The PerlFoundry name, logo, badge, and other branding
  assets are excluded from these licenses.
- Third-party materials remain subject to their respective
  licenses and copyright notices.

Licensing of this repository does not constitute an opt-in
to any PerlFoundry AI training dataset.

**Better AI for Perl. Built in the open.**