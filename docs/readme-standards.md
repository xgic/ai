# README standards for public XGIC repositories

**Status:** Living  
**Audience:** Maintainers, contributors, AI agents (including Grok Build)  
**Authority:** Prefer this document in [xgic/ai](https://github.com/xgic/ai) over forked copies.

The repository **README** is the first impression for humans and the primary orientation surface for agents. Every public `xgic/*` repository should meet these bars.

---

## Goals

A strong XGIC README:

1. States **what the repo is** and **who it is for** in the first screenful.  
2. Separates **product vision/benefits** from **architecture jargon** (ADRs belong in dedicated sections).  
3. Gives a **Quick start** before long tutorials.  
4. Links **full `https://github.com/xgic/...` URLs** (and PyPI/GHCR where relevant).  
5. Stays **public-safe** ([BASE-STANDARDS](BASE-STANDARDS-FOR-ORCHESTRATED-REPOS.md)).  
6. Points agents to **AGENTS.md** and the [ecosystem catalog](ecosystem/catalog.md).

---

## Recommended structure

Adapt by repo type (library, CLI module, image producer, template). Prefer this order:

1. **Title + badges** (license, CI, PyPI/release/GHCR as applicable)  
2. **One-sentence positioning** + audience (human / AI)  
3. **Vision** or **Why this exists** (outcomes, not internal process dumps)  
4. **Quick start** (copy-pasteable; link to deeper guides)  
5. **Features / benefits** (tables welcome)  
6. **Architecture / ecosystem** (dual-repo, modules, diagrams in fenced text)  
7. **XGIC standards** (ADR and hub links—not only in the lede)  
8. **Commands / API**  
9. **Contributing + license**  

### Dual-repo products (`*-dev` + clean template)

Follow [ADR-0001](adr/0001-xgic-gitlab-architecture-and-repository-naming.md):

| Repo | README emphasis |
|------|-----------------|
| `*-dev` producer | Image/GHCR, who should **not** use it for app starts, link to template |
| Clean template | **Optimal app start**, Quick start, image pin, XGIC CLI for humans and agents |

Reference implementations:

- Producer: [payload-cms-dev](https://github.com/xgic/payload-cms-dev)  
- Template: [payload-cms](https://github.com/xgic/payload-cms)  
- CLI modules: [cli](https://github.com/xgic/cli), [dev-cli](https://github.com/xgic/dev-cli), [payload-cms-cli](https://github.com/xgic/payload-cms-cli)  

---

## Badges (shields.io)

### Universal (every public repo)

| Badge | When | Pattern |
|-------|------|---------|
| **License** | Always | Static Apache-2.0 → `LICENSE` |
| **CI** | When Actions exist | `https://github.com/xgic/<repo>/actions/workflows/<file>.yml/badge.svg` |

### By repository type (required sets)

Choose the set that matches the repo’s **primary deliverable**. Do not invent one-off badge layouts.

#### Image producers (`*-dev` that publish GHCR)

**Required, in this order:**

1. License, linked to `LICENSE`
2. Docker image, linked to the Docker documentation
3. GHCR package. Encode a hyphen in the badge message as `--`. Link to `https://github.com/users/xgic/packages/container/package/<package>`
4. Release, linked to that repository's releases
5. CI, linked to the pull-request workflow badge

A Docker Compose badge follows the Docker image badge when the producer ships Compose used to develop or smoke the image. The Docker image badge stays. Stack badges follow CI. Each stack badge shows the major.minor of a committed pin and changes in the same pull request as that pin.

Reference: [wagtail-dev](https://github.com/xgic/wagtail-dev). [gitlab-dev](https://github.com/xgic/gitlab-dev) is the producer whose Compose stack lives on [gitlab](https://github.com/xgic/gitlab) ([ADR-0001](adr/0001-xgic-gitlab-architecture-and-repository-naming.md)).

**GitHub Release is mandatory for final image lines.** Publishing only to GHCR (or only creating a git tag) is an
incomplete release. Prefer:

1. CHANGELOG entry for `X.Y.Z` on `main`  
2. Annotated tag `vX.Y.Z` after human LGTM for that release line  
3. CI: multi-arch GHCR push **and** GitHub Release create/update on `v*` (example: [gitlab-dev publish.yml](https://github.com/xgic/gitlab-dev/blob/main/.github/workflows/publish.yml))  

PyPI modules still follow [python-package-release.md](python-package-release.md). Image producers use the same
**Release-required** rule with GHCR as the distribution channel.

### One version for a template and its image

The image producer, the GHCR tag, and the template that pins that image use one semantic version.

For each pair, the same `X.Y.Z` is:

- the producer repository's stable GitHub Release `vX.Y.Z`
- the GHCR tag `name:X.Y.Z`
- the template repository's GitHub Release `vX.Y.Z`

The template's committed image reference is `name:X.Y.Z`. A template release exists only for a version the producer has published. Template changes that do not change the pin ship in the next release that changes the pin.

Consumers pin that tag. The registry digest stays in the release record. `latest` is published and moves when a stable `X.Y.Z` is published. A `main` build publishes the `main` tag. Upstream product tags, such as GitLab EE, keep the vendor's version.

#### Clean templates (consume published image / Compose stack)

**Required, in this order,** when the template pins a GHCR image. Reference: [wagtail](https://github.com/xgic/wagtail/blob/main/README.md).

1. License, linked to `LICENSE`
2. Docker Compose, linked to the Docker Compose documentation
3. Producer release: `https://img.shields.io/github/v/release/xgic/<producer>?label=<producer>&logo=github`, linked to that producer's releases
4. GHCR image of the consumed package, with hyphens in the badge message encoded as `--`
5. Use this template, linked to `https://github.com/xgic/<repo>/generate`
6. CI, linked to the pull-request workflow badge

Stack badges follow that row. Each one shows the major.minor of a committed pin and changes in the same pull request as that pin. A Dev Containers badge follows the row only when the quick start is a Dev Container.

#### PyPI libraries / CLI modules

**Required when published, in this order:** License, PyPI, Python from `pypi/pyversions`, stable GitHub Release, CI. Reference: [gitlab-cli](https://github.com/xgic/gitlab-cli).

A static Python badge, or `include_prereleases` while a stable release exists, is outside this row. A producer release badge and a GHCR badge follow CI only when that repository documents a consumed image.

```markdown
[![PyPI](https://img.shields.io/pypi/v/<dist>.svg)](https://pypi.org/project/<dist>/)
[![Python](https://img.shields.io/pypi/pyversions/<dist>.svg)](https://pypi.org/project/<dist>/)
[![Release](https://img.shields.io/github/v/release/xgic/<repo>)](https://github.com/xgic/<repo>/releases)
```

Until the first PyPI release, omit PyPI version badges (they 404 or show “not found”); keep License + CI + static Python if useful.

#### Standards / docs hubs (e.g. `xgic/ai`)

License + docs/ADR/style static badges as needed. Prefer **working** static badges over decorative ones.

### GHCR badge rules

- Link target: `https://github.com/users/xgic/packages/container/package/<package-name>`  
  (user-owned packages under the `xgic` account use `/users/xgic/…`, not `/orgs/xgic/…`).
- Label message is the **package name** (e.g. `payload-cms-dev`, `xgic-gitlab`), not necessarily the repo name.
- Pair GHCR with **Release** for version signal (native GHCR version badges are often unreliable).
- In shields **path-style** badges, encode a hyphen in the message as **double hyphen** (`payload--cms--dev`, `xgic--gitlab`). Prefer `static/v1?label=…&message=…` when multi-hyphen path parsing is fragile.

### Broken badge prevention

**Avoid broken static badge paths:** multi-hyphen messages without encoding (e.g. `badge/docs-style-guide-informational`) parse incorrectly and return **404**. Prefer:

```markdown
[![Style](https://img.shields.io/static/v1?label=docs&message=style%20guide&color=informational)](docs/documentation-style.md)
```

or encode hyphens per [Shields static badge docs](https://shields.io/badges).

Before opening a README PR: open each badge URL in a browser or `curl -I` and confirm **200** (or an intentional “no releases yet” release badge, not a shields parse 404).

---

## Style

- Sentence case headings ([documentation-style.md](documentation-style.md))  
- Prefer **Docker Compose** (full product name) in operator prose  
- Soft-wrap new prose ~80–100 characters where practical  
- No private hosts, private tracker IDs, financial strategy, or pre-release confidential product lore  

---

## Checklist (README PR)

- [ ] First screen states purpose and audience  
- [ ] Quick start present (or justified absence for pure standards hubs)  
- [ ] Architecture / ADR links not crowding the lede  
- [ ] **Badge set matches repo type and the order in this document** (image producer / template / PyPI module / hub)
- [ ] Image producers use License, Docker image, GHCR, Release, and CI, in that order
- [ ] A template that pins a GHCR image uses License, Docker Compose, the producer release, the GHCR package, Use this template, and CI, in that order
- [ ] A template that pins a GHCR image uses the same `X.Y.Z` as the producer release and the image tag  
- [ ] Badges resolve (no shields 404); GHCR package URL matches the published package name  
- [ ] Full HTTPS links to sibling `xgic/*` repos  
- [ ] AGENTS.md / catalog / BASE-STANDARDS linked  
- [ ] Public-safe scan clean  

---

## Related

- [BASE-STANDARDS-FOR-ORCHESTRATED-REPOS.md](BASE-STANDARDS-FOR-ORCHESTRATED-REPOS.md)  
- [community-health.md](community-health.md)  
- [documentation-style.md](documentation-style.md)  
