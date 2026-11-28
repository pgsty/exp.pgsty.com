---
title: "Release Notes"
linkTitle: "Release"
description: "A bilingual release note for every pg_exporter repository tag"
weight: 40
type: blog
icon: fa-solid fa-tags
sidebar_root_for: self
sidebar_root_link_self: true
toc_root: true
outputs: [HTML, RSS, print, markdown]
# The archive publishes the compact table form: 37 notes are for scanning, not
# paging. `blog_index_toggle` keeps the row and card forms one control away.
blog_index: table
blog_index_toggle: true
# The whole section reads immersively: a hero opening drawn from the section
# image, no sidebar, and a term-cloud-free flow rail. The index carries the
# keys itself -- a cascade never applies to the page declaring it -- and passes
# the same recipe to every note below it.
images: [img/pg_exporter-release.webp]
featured_image: hero
sidebar_enabled: false
toc_taxonomies: false
cascade:
  type: blog
  outputs: [HTML, print, markdown]
  images: [img/pg_exporter-release.webp]
  featured_image: hero
  toc_style: flow
  toc_taxonomies: false
  sidebar_enabled: false
  reading_time: true
  share: [x, linkedin, reddit, hackernews, telegram, weibo, email, copy]
---

This archive covers all **37 repository tags**, from `v0.0.1` to `v{{< param version >}}`, with one English and Chinese note per version.

Of these versions, 35 have GitHub Releases; `v0.0.1` and `v0.0.5` have Git tags only. Dates use the release time, or the commit time for tag-only versions, in Asia/Shanghai (`UTC+08:00`).

For current packages and installation commands, use [Downloads](/download/).
