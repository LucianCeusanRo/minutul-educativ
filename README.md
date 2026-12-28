# Minutul educativ

One-minute explainers on IT, networking and cyber news, with an animated character (Netty). English voice, Romanian on-screen text. Every episode is checked against primary sources; cyber episodes come with fix steps.

Site: https://lucian-ceusan.vercel.app/minutul-educativ · Cyber fixes: https://lucian-ceusan.vercel.app/rezolvari-cyber · Author: [Lucian Ceușan](https://lucian-ceusan.vercel.app) ([LinkedIn](https://www.linkedin.com/in/lucian-ceusan-7a9179210))

I am a beginner learning to program. The videos are made with AI-assisted tools; I explain public advisories and link every source.

## Episodes

| # | Topic | Status | Site | GitHub | LinkedIn |
|---|-------|--------|------|--------|----------|
| 3 | FortiWeb CVE-2026-142383: the patch does not remove backdoor accounts | Page and video online | [guide](https://lucian-ceusan.vercel.app/rezolvari-cyber/fortiweb-cve-2026-142383) | [episodes/03-fortiweb](episodes/03-fortiweb) | [post](https://www.linkedin.com/feed/update/urn:li:activity:7543333461445709824/) |

Other episodes (1, 2, 4–10) are in preparation and are **not published yet**. Their post texts, re-checked on 28 Dec 2026, are in [episodes/_verification-2026-12-28](episodes/_verification-2026-12-28).

![Episode 3 preview](docs/ep3-fortiweb.jpg)

## How an episode is made

1. Pick a recent news item and read the primary source (vendor advisory, official statement).
2. Write a short script; anything I cannot confirm is left out or marked as reported by others.
3. Make the video with AI-assisted tools and publish it with the sources in a comment.
4. For cyber topics, add a fix guide on the site and an `episodes/NN-name` folder here.

## Repo layout

```
episodes/
  03-fortiweb/        README with facts, 5 fix steps, sources; post.md (EN + RO)
  _verification-2026-12-28/   re-checked post texts for the next episodes
```

The video files live on the site and on LinkedIn, not in this repo.

## License

Texts: CC BY 4.0. No secrets or private data are stored here.
