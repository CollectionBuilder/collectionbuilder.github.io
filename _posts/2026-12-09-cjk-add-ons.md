---
layout: post
title: 'CollectionBuilder for Japanese and Chinese collections: CJK search, static IIIF, a new theme and CB-multilingual'
subtitle:
author: Satoru Nakamura (The University of Tokyo)
publish-date: December 9, 2026
tags: [cb-add-on,multilingual,cb-csv,community]
short_description: 'Three cb-add-ons and a new built-on template for collections in Japanese, Chinese, Korean and more than one language.'
---

Hello from Vancouver!
Over the past months I have been building CollectionBuilder sites for Japanese collections: rare books, a local magazine from the 1980s, and a large library collection of scanned books.
CollectionBuilder turned out to be a great fit: a CSV, a folder of images, and a static site that anyone can host.
But a few things that English-language collections take for granted did not work for Japanese and Chinese material.
This post introduces three cb-add-ons that fill those gaps, a new built-on template, CB-multilingual, that brings them together for sites in more than one language, and a demo site that uses them.

All three follow the usual cb-add-on pattern: you copy the add-on's files into a CB-CSV project, and nothing that is already there is overwritten.
The few lines you do change in CB-CSV's own files are listed, file by file, in each README.
If you do not add them, your site stays exactly as it is.

## The problem

**Search returns nothing.**
Japanese and Chinese are written without spaces between words.
CollectionBuilder's search uses lunr.js with its English settings, which trims anything that is not a Latin letter or digit from each word.
Kanji and kana are not, so a Japanese query becomes empty.
Type 実録 ("veritable records"), two characters that appear exactly so in an item title, and you get 0 results.

**Scanned books and magazines want IIIF.**
Many East Asian collections are bound volumes: dozens or hundreds of page images per item.
They are best viewed in a IIIF viewer such as Universal Viewer or Mirador.
CollectionBuilder can already show a manifest that someone else publishes, but making your own usually means running an image server and a repository that writes manifests.
For a small project, that is exactly the infrastructure CollectionBuilder lets you avoid.

**The look.**
This is not specific to Asian material, but a site of rare books and page images asks for a quieter, more catalogue-like design, and many visitors now expect a dark mode.

## Three add-ons

### 1. CJK Search (cjk-search_cb-add-on)

The add-on gives the search page and the browse page's filter box new rules, from the [cjk_index](https://rubygems.org/gems/cjk_index) gem (on RubyGems).
A copy of the gem's Jekyll plugin comes with the add-on, in `_plugins/`, so there is nothing to install and the `Gemfile` does not change.
The search index is built when the site is built, from the fields you already marked `index` in `_data/config-search.csv`.
Japanese and Chinese text is split into overlapping two-character pieces ("bigrams": 鳥瞰図 → 鳥瞰, 瞰図), so a query matches wherever it appears inside a field, with no dictionary.

It also treats as the same the differences that readers do not care about:

- old and new forms of kanji (圖 and 図)
- hiragana and katakana, full- and half-width characters
- optionally, Traditional and Simplified Chinese (實錄 and 实录)

English still works as before.

Setup: copy the files and change one line in each of two pages:

```
pages/search.md:  layout: search  →  layout: search-cjk
pages/browse.md:  layout: browse  →  layout: browse-cjk
```

In a CB-CSV site, the fields from `_data/config-search.csv` and Japanese old/new kanji matching are enabled automatically.
To also match Simplified and Traditional Chinese, add two lines in `_config.yml`:

```yaml
# _config.yml (optional: add Chinese variant matching)
cjk_index:
  variants: [ja, zh]
```

`[ja, zh-safe]` is a gentler choice for Japanese collections: Simplified queries still work, but pairs that are different characters in Japanese stay apart.

The stock `search` and `browse` layouts are not touched, so switching back is one line per page.

{% include feature/image.html objectid="/images/blog/cjk-add-ons/01-start-search.png" alt="Stock CB-CSV search page: 0 results for 実録" caption="Stock CB-CSV search: 0 results for 実録" %}

{% include feature/image.html objectid="/images/blog/cjk-add-ons/10-cjk-search.png" alt="Search page with the CJK Search add-on: 1 result for 実録, with the match marked" caption="With the add-on: 1 result for 実録, with the match marked" %}

You can compare the stock search and the add-on side by side on the [comparison page](https://nakamura196.github.io/cb-ja-demo/compare.html) of cb-ja-demo (see below), or watch a [2-minute video](https://www.youtube.com/watch?v=me46kC3JU8Q).

### 2. Static IIIF (static-iiif_cb-add-on)

The add-on makes a IIIF Presentation 3 manifest for each item when the site is built, from the metadata CSV you already have.
The work is done by a copy of the [static_iiif](https://github.com/nakamura196/static_iiif) library, which comes with the add-on in `_plugins/`, so here too there is nothing to install.
It needs no new columns: it finds the images the way CollectionBuilder already lists them.

- An item with one image: its `object_location`.
- A compound object: the `object_location` of each child row, in CSV order.
- An item that already has a manifest elsewhere: the `manifest` column, left as it is.

The other fields in `_data/config-metadata.csv` go into the manifest's metadata, under their display names, with no `_config.yml` boilerplate needed.
Choose the new item layout with `display_template` `iiif`, and the item page shows the manifest in Universal Viewer, with a link to the manifest and a button to open it in Mirador.
The viewer is also an include, so you can put any manifest on a content page.

For deep zoom without an image server, `rake generate_iiif` writes static IIIF Image API level 0 files: a few fixed sizes of each image, and tiles only for large images (over 4000 px by default).
A small photo costs a handful of files; a large map gets full deep zoom.

If your images already live on a library's or university's IIIF image server, put each image's `info.json` URL in `object_location`.
The add-on reads the image sizes once into a small CSV, and builds the manifests from there.

In every case the CSV stays the source of truth, and the manifests are rewritten at every build.

{% include feature/image.html objectid="/images/blog/cjk-add-ons/20-iiif-item.png" alt="An item page with Universal Viewer showing a three-page book" caption="An item page with Universal Viewer: a three-page book whose manifest was made at build time" %}

### 3. Museum Theme (museum-theme_cb-add-on)

The theme gives the whole site a new look: white and navy, bold sans-serif headings, and a compact one-row header with the site name, menu and search.
It has a dark palette too, and an optional light/dark switch in the menu.
It follows the visitor's system setting until they choose, and remembers the choice.
The styles work through Bootstrap 5.3's CSS variables, so CollectionBuilder's own pages (browse, search, item pages, modals) follow without changes to their templates.
Fonts are picked by the page language, so the same theme works for English, Japanese, Chinese and Korean.
There is also an optional home page layout with a large search box, example queries and a grid of items.

A theme changes every page, so this is the one add-on that needs a few lines in CB-CSV's own files: an `@use` line in `_sass/_custom.scss`, one line in the head, and one include in `_layouts/default.html` in place of the banner and menu.
The README also explains how to make your own theme the same way, without touching CB-CSV's templates.
The same files are available as a gem (cb-museum-theme), for sites that prefer to update the theme with `bundle update`.

{% include feature/image.html objectid="/images/blog/cjk-add-ons/30-modern-browse.png;/images/blog/cjk-add-ons/31-modern-dark.png" alt="The browse page with the Museum Theme, light colours;The same page in dark colours" caption="The browse page with the theme;The same page after clicking the light/dark switch" %}

## CB-multilingual: a built-on template

A Japanese collection also needs Japanese buttons and headings, and often an English version of the same site.
After talking with the CollectionBuilder team, this became a new "built-on" template rather than a change to CB-CSV, so that English-only sites stay exactly as simple as they are.

[CB-multilingual](https://github.com/CollectionBuilder/cb-multilingual) is CB-CSV with the three add-ons already installed, plus two things:

- **Interface in any language.** Every word the templates print comes from one file per language in `_data/locale/`: English, Japanese, Simplified and Traditional Chinese, Korean, Spanish and German are included. Set `lang:` in `_config.yml`, or add a language by copying one file. Keys missing from a file fall back to English.
- **Several languages at once.** List them under `languages:` in `_config.yml`, and one repository publishes the site in each language (English at the root and Japanese at `/ja/` in the demo), with a language menu in the menu bar. Switching languages keeps your search words and browse filters. The second language reuses the images and IIIF files of the first, so it adds little to the size of the site.

Its demo data puts 15 of CB-CSV's own demo items (University of Idaho) next to 11 items from the University of Tokyo, which have English titles and descriptions, with the original Japanese, Chinese and Korean text kept in their own fields.

Try it: https://collectionbuilder.github.io/cb-multilingual/ (Japanese: https://collectionbuilder.github.io/cb-multilingual/ja/).
To start your own, click "Use this template".

## See it in action

**cb-ja-demo**: https://nakamura196.github.io/cb-ja-demo/ (English: https://nakamura196.github.io/cb-ja-demo/en/)
About 60 items from the University of Tokyo Digital Archives: rare botanical books from the Agricultural Library, the Annals of the Joseon Dynasty, and the Ogura Collection.
Most images stay on the university's IIIF server; two items have their images in the repository and get their manifests from static_iiif at build time.
Try searching 鳥瞰図, 図譜 or 实录.

The same approach also scales.
A large Japanese library collection (about 1,600 items and 118,000 images) migrating from Omeka S now generates all its manifests, including tables of contents for 600 items, from CSV files at build time.

## A short walkthrough

To see the add-ons step by step, follow the [walkthrough in the CB docs](https://collectionbuilder.github.io/cb-docs/docs/walkthroughs/cjk-walkthrough/).
It starts from a fresh CB-CSV project, loads the demo data of CB-multilingual, and adds the three add-ons one at a time, each with a short check (for example, 実録 goes from 0 to 1 result).
It ends with publishing on GitHub Pages with GitHub Actions, which CB-CSV's own plugins need too.
It takes about an hour.

## Status and next steps

- **The three add-ons** are ready as `cjk-search_cb-add-on`, `static-iiif_cb-add-on` and `museum-theme_cb-add-on`, each with an English and a Japanese README, an example site and an MIT license. None of them needs a gem.
- **CB-multilingual** is ready as a built-on template, with an English and a Japanese README and a guide to adding languages (`docs/localization.md`).
- All four now live in the CollectionBuilder organization on GitHub.
- The code the add-ons copy keeps its own home: [cjk_index](https://github.com/nakamura196/cjk_index) (also on RubyGems), [static_iiif](https://github.com/nakamura196/static_iiif) and [cb-museum-theme](https://github.com/nakamura196/cb-museum-theme).

If you work with Japanese, Chinese or Korean collections, or with any language that does not put spaces between words, I would love to hear how this works for you.
Issues and pull requests on the repositories are very welcome.

- [cjk-search_cb-add-on](https://github.com/CollectionBuilder/cjk-search_cb-add-on)
- [static-iiif_cb-add-on](https://github.com/CollectionBuilder/static-iiif_cb-add-on)
- [museum-theme_cb-add-on](https://github.com/CollectionBuilder/museum-theme_cb-add-on)
- [cb-multilingual](https://github.com/CollectionBuilder/cb-multilingual)
