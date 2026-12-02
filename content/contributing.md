---
title: Contribution Guide
summary: How indie game developers and studios can contribute projects, tools, and knowledge to indiegamedev.org.
type: blog
---

## Purpose

indiegamedev.org is a community-maintained archive for independent game developers. It exists to document who is making games, what they are building, and what other developers can learn from their work.

This is not a general link directory, advertising service, release calendar, or backlink exchange. A contribution should add useful context and connect the submitted work to the people responsible for it.

## Identity and Accountability

Contributors must have a developer profile and be connected to a studio profile before adding games, tools, articles, tutorials, videos, or news.

This establishes clear ownership of each part of the site. Visitors should be able to understand who created the work, and maintainers should know who is responsible for the submitted content and can answer questions about it.

A developer profile does not require a legal name. An established public name or handle is acceptable, but the profile must represent a real person with a genuine connection to independent game development. It should provide enough context to distinguish that person from an anonymous promotional account.

Do not create profiles for other people or claim a connection to a studio without their permission.

## How Content Is Connected

Content follows this ownership structure:

1. A developer profile identifies the person contributing to the community.
2. A studio profile identifies the solo developer or team responsible for the work and links to its developers.
3. Games, tools, and other entries are filed under that studio and use the appropriate studio taxonomy in front matter.

Solo developers should still create a studio profile for their work. The studio may use the same public name as the developer or the name under which they publish projects.

The site currently associates individual entries with studios. The studio page is where the developers behind that work should be identified.

## What Makes a Useful Contribution

Good contributions include:

- Developer and studio profiles that explain who is doing the work.
- Games with meaningful descriptions and development context.
- Open-source games that other developers can study or build.
- Engines, plugins, libraries, and tools used to make games.
- Technical articles, tutorials, development logs, and postmortems.
- Videos or news with a clear connection to the contributing developer or studio.
- Corrections and substantial improvements to existing entries.

Descriptions should explain what the project is, who made it, and why it is relevant to indie game developers. Firsthand experience, technical details, lessons learned, and honest development history are especially valuable.

Work-in-progress projects are welcome when their pages provide real development context. A placeholder page, store link, press release, or marketing description by itself is not enough.

## Contributions We Do Not Accept

Do not submit a pull request whose primary purpose is to add a backlink, advertise a product, improve search ranking, or place a project in another directory.

The following submissions may be closed without being added:

- Link-only entries or profiles with little original context.
- Promotional copy that does not provide useful development information.
- Unrelated products, services, websites, or general-purpose directories.
- Bulk-generated or automated submissions without meaningful human involvement.
- Generic summaries of public information presented without firsthand knowledge.
- Profiles submitted without the knowledge or permission of the person or studio represented.
- Submissions whose author cannot explain the work or respond to review feedback.

Maintainers may decline technically correct or well-formatted submissions when they do not fit the purpose of the community.

## Developer Profiles

Developer profiles live in `content/devs/`, with one Markdown file per developer. For example:

```text
content/devs/example-developer.md
static/images/devs/example-developer.jpg
```

A developer profile should include:

- A public name or established handle.
- A profile picture or personal avatar.
- A meaningful introduction and game-development background.
- The developer's interests, experience, or current work.
- A link to the studio profile they work through.
- Relevant personal, portfolio, source repository, or social links.

The profile should be written or approved by the person it represents.

## Studio Profiles

Studio profiles live in a folder containing an `_index.md` file. For example:

```text
content/studios/example-studio/_index.md
static/images/studios/example-studio/banner.jpg
```

A studio profile should include:

- A studio name and representative image.
- A description of the studio and the kind of work it creates.
- Links to the developer profiles of the people behind it.
- Relevant official websites, repositories, or social links.

A studio may represent a registered company, an informal team, or one solo developer. General-purpose websites, fan communities, promotional directories, and unrelated documentation projects are not studios.

## Games, Tools, and Publications

Entries live inside the contributing studio's folder under the matching section:

- `content/games/`
- `content/tools/`
- `content/articles/`
- `content/tutorials/`
- `content/videos/`
- `content/news/`

For example, a studio named `example-studio` would place a game at:

```text
content/games/example-studio/example-game.md
static/images/games/example-studio/example-game.jpg
```

A studio only needs folders for sections where it has real entries.

Every entry should include accurate front matter, an appropriate image, and a meaningful body. A game entry can look like this:

```yaml
---
title: Example Game
date: 2026-08-21
summary: A short description of the game.
game_studios:
  - example-studio
game_tags:
  - puzzle
  - open-source
image: /images/games/example-studio/example-game.jpg
image_alt: Screenshot of Example Game
external_url: https://example.com
---
```

Use the matching taxonomy for each section:

- Games use `game_studios` and `game_tags`.
- Tools use `tool_studios` and `tool_tags`.
- Articles use `article_studios` and `articles_tags`.
- News uses `news_studios` and `news_tags`.
- Tutorials use `tutorial_studios` and `tutorial_tags`.
- Videos use `video_studios` and `video_tags`.

Images should follow the same section and studio structure under `static/images/`. Reference them in front matter using their public `/images/` path. Use images you own or have permission to distribute, optimize them for the web, and include useful alternative text.

## AI-Assisted Contributions

AI tools may help with writing, translation, code, or formatting, but the contributor remains responsible for every part of the submission.

Contributors must personally review and understand what they submit, verify its accuracy, and be able to maintain it. AI assistance should help a developer communicate real knowledge or experience; it should not manufacture an identity, invent experience, or replace participation in the community.

## Submission Process

Before adding a project or publication:

1. Add or update your developer profile in `content/devs/`.
2. Add or update your studio profile in `content/studios/` and identify its developers.
3. Choose the section that best fits the contribution.
4. Add the entry under the matching studio folder.
5. Add its image under the matching path in `static/images/`.
6. Check the front matter, description, attribution, and links.

If you are new to Git, you can fork the repository on GitHub, edit the appropriate files in your fork, and open a pull request. For larger changes, work locally:

```bash
git clone https://github.com/YOUR_USERNAME/indiegamedev.org.git
cd indiegamedev.org
git checkout -b feature/add-example-studio
```

After making your changes:

```bash
git status
git diff
git add content/devs/example-developer.md content/studios/example-studio/_index.md content/games/example-studio/example-game.md static/images/devs/example-developer.jpg static/images/studios/example-studio/banner.jpg static/images/games/example-studio/example-game.jpg
git commit -m "Add example developer, studio, and game"
git push origin feature/add-example-studio
```

Then open a pull request to the main repository.

## Pull Request Checklist

Before submitting a pull request:

- Confirm that the developer, studio, and submitted work are connected clearly.
- Explain what you added and your relationship to it.
- Verify names, descriptions, attribution, images, and links.
- Make sure the submission contains useful context rather than only promotional material.
- Use only images and text you have permission to distribute.
- Run the site locally with Hugo when available, or check the deploy preview.
- Be prepared to answer questions and address review feedback.

Accepted contributors are encouraged to keep their profiles and projects accurate over time.

<p><a class="igd-post-button igd-post-button--primary" href="https://github.com/indiegamedevs/indiegamedev.org" target="_blank" rel="noopener noreferrer">Contribute on GitHub</a></p>
