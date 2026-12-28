<p align="center"><img src="docs/assets/banner.png" alt="blog-astro-src: A personal blog built with Astro for Markdown and MDX posts" width="880"></p>
<p align="center"><strong>A personal blog built with Astro for Markdown and MDX posts</strong></p>
<p align="center"><a href="https://github.com/conao3/blog-astro-src/stargazers"><img src="https://img.shields.io/github/stars/conao3/blog-astro-src?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#quick-start">Quick Start</a> | <a href="#features">Features</a> | <a href="#screenshots">Screenshots</a> | <a href="#credit">Credit</a></p>

# blog-astro-src

Maintaining a static technical blog with syntax-highlighted code, mathematical notation, and interactive MDX components often requires wiring together separate build pipelines. `blog-astro-src` is the Astro 7 source repository for [a.conao3.com](https://a.conao3.com), combining Markdown and MDX authoring with React, Expressive Code, KaTeX, sitemap generation, and RSS feeds.

## Quick Start

This repository requires Node.js `>=26` and enforces `pnpm` (`only-allow pnpm`). Install dependencies and start the local development server:

```sh
git clone https://github.com/conao3/blog-astro-src.git
cd blog-astro-src
pnpm install
pnpm run dev
```

Build the production site and preview the generated output locally:

```sh
pnpm run build
pnpm run preview
```

## Features

- Static site generation powered by Astro 7 for Markdown and MDX posts
- React integration for interactive components inside MDX articles
- Code block highlighting with Expressive Code
- Mathematical typesetting via KaTeX
- Automatic XML sitemap and RSS feed generation

## Screenshots

### Home

![Home](images/home.png)

### Post

![Post](images/post.png)

### MDX

![Mdx](images/mdx.png)

## Credit

This site started from the official Astro Blog template, inspired by the Bear Blog theme.

## License

Licensed under the [Apache-2.0](LICENSE) License.
