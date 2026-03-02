# Talent Intelligence Hub

Internal tool for the Crusoe Talent Intelligence team. A single-page library for all TI artifacts — sourcing strategy, competitive intel, learning resources, and partnership frameworks.

## Live Site

Hosted via GitLab Pages. Once deployed, accessible at:
```
https://<your-gitlab-username-or-group>.gitlab.io/<repo-name>/
```

If hosted on Crusoe's internal GitLab instance, the URL will follow your organization's GitLab Pages domain.

---

## What's in this repo

| File | Purpose |
|---|---|
| `index.html` | The full Talent Intelligence Hub — all logic, styles, and data in one file |
| `.gitlab-ci.yml` | GitLab CI pipeline that publishes the site to GitLab Pages automatically |
| `README.md` | This file |

---

## How to deploy

1. Push this repo to GitLab (any branch set as default — usually `main`)
2. GitLab automatically runs the pipeline defined in `.gitlab-ci.yml`
3. The site goes live at your GitLab Pages URL within ~2 minutes
4. Any future push to `main` automatically redeploys

To check deployment status: **Build → Pipelines** in the left sidebar.

---

## How to update the hub

All artifact data lives inside `index.html` in the `SAMPLE_DATA` array in the `<script>` block. To add, edit, or remove artifacts:

1. Open `index.html` in any text editor
2. Find the `SAMPLE_DATA` array (search for `const SAMPLE_DATA`)
3. Add or edit artifact objects following the existing format:

```js
{
  id: 'unique-id',          // must be unique
  type: 'job',              // job | pipeline | comp | market | partner
  title: 'Artifact Title',
  desc: 'Short description shown on the card.',
  content: 'Full notes shown in the detail modal.',
  tags: ['tag1', 'tag2'],
  status: 'live',           // live | draft | review
  link: 'https://...',      // Claude artifact link for the ↗ button
  createdAt: Date.now()
}
```

4. Save the file and push to `main` — the site redeploys automatically.

---

## Category types

| Type key | Category label | Color |
|---|---|---|
| `job` | Sourcing Strategy | Gold |
| `pipeline` | Learning & Development | Teal |
| `market` | Competitive Intelligence | Orange |
| `comp` | Public Assets | Sky blue |
| `partner` | Partnerships | Electric blue |

---

## Access control

**GitLab.com (public):** By default, GitLab Pages sites are public. To restrict access, go to **Settings → General → Visibility** and set the project to Private, then enable Pages access control under **Settings → Pages**.

**Self-managed GitLab (Crusoe internal):** If this repo lives on Crusoe's internal GitLab instance, the Pages site is only accessible within your network by default. No additional configuration needed for internal-only access.

---

*Talent Intelligence · Crusoe · Internal*
