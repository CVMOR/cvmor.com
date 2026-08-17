# CVMOR site setup

This project uses Hugo and the Stack theme. The theme is downloaded automatically as a Hugo module.

## Before uploading

1. Replace the placeholder content under `content/`.
2. Replace `assets/img/avatar.svg` if you want a photograph or different mark.

## Upload to the existing repository

Copy the contents of this folder into the repository root, commit them, and push to its default branch. The included workflow in `.github/workflows/deploy.yml` builds and publishes the site automatically.

Then follow `DNS-PORKBUN.md` to connect the domain.

## Add a blog post

Create a folder such as `content/post/my-new-post/` and put an `index.md` file inside:

```yaml
---
title: "My new post"
description: "One-sentence summary"
date: 2026-08-17
draft: false
categories:
  - Projects
tags:
  - Engineering
---

Write the post here in Markdown.
```

## Preview locally

Install the Hugo Extended edition, then run:

```sh
hugo server -D
```

Open the local address printed by Hugo. Stop the server with `Ctrl+C`.
