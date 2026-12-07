# mohdrashid9678.github.io

Personal portfolio of **Mohd Rashid**, software engineer (backend, distributed systems, eBPF, AI agents).
Plain HTML/CSS/JS, no build step, hosted on GitHub Pages.

## Structure

```
index.html            Home: intro, recent updates, experience + toolbox, selected work,
                      writing, problem solving, hackathons (hidden while empty), contact
projects.html         All projects (search + tag filter, state kept in the URL)
writing.html          All Substack articles (search + tag filter once there are 3+ posts)
assets/js/data.js     ← ALL CONTENT LIVES HERE
assets/js/main.js     Rendering logic
assets/css/style.css  Styles (light default + dark toggle, responsive, reduced motion, print)
assets/img/           favicon.svg (add profile.jpg here to override the GitHub avatar)
```

## Updating content

Edit `assets/js/data.js`; every section is driven from it. Search for `TODO` to find optional details.

- **Featured projects:** `pinned: true` puts a project on the home page, in the order listed (keep it in sync with your GitHub pins). The first pinned project gets the large card; its `stats` render as the load-test table.
- **Add a project:** append to `projects` (`title`, `tagline`, `description`, `language`, `tags`, `date`, `url`, optional `metric` / `status`).
- **Add an article:** append to `articles` (`title`, `description`, `tags`, `date`, `url` → Substack post). `upcoming: true` shows "Coming soon" instead of a date; the current entry is a sample, so when your first post is out, replace its title/description/url, set `date` and delete `upcoming`.
- **Hackathons:** add entries to `hackathons` and the section and nav link appear automatically.
- **Profile links:** `links` is shown everywhere (intro, Problem solving, Contact, footer) in the order listed. `main: true` adds the "Main profile" label (currently LeetCode).
- **Competitive programming:** set `stat` on the LeetCode / AtCoder links (e.g. `"Rating 1650 · Knight"`) to show it next to the profile.
- **Photo:** save a square picture as `assets/img/profile.jpg` and set `profile.photo` to that path.
- **Résumé:** drop the PDF in `assets/` and set `profile.resume`.

## Layout rules

Every home section uses the same structure, so spacing and alignment stay identical:
`section.section` → `header.section-head` (number, title, one-line note) on top, then
`div.section-body` below. Headings and content start at the same left edge as the intro.
Lists are `ul.rows` of `li.row` (fixed-width key column + body); projects are `.card`s.
Every link uses the same style: text colour + underline, accent colour on hover. Buttons are the only exception.

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy

Push to `main`, then **Settings → Pages → Source: Deploy from a branch → `main` / root**.
