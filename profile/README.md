# The Mischief Department

Open-source, self-hosted apps for the home lab, MIT licensed. Each one runs on a single machine or a small k3s cluster,
keeps its data in your own Postgres (or in the browser), and ships with a step-by-step guide.

## The apps

| Repo | What it is | Stack |
|---|---|---|
| [mischief-split](https://github.com/The-Mischief-Department/mischief-split) | Expense splitting for friends and housemates (fork of SplitPro) | Next.js, Postgres |
| [gym](https://github.com/The-Mischief-Department/gym) | Workout tracker: plans, exercise library, cardio, nutrition and health data, API and MCP | FastAPI, React, Postgres |
| [lifeos](https://github.com/The-Mischief-Department/lifeos) | Life planning: goals, roadmaps, budgets, risks and reviews | FastAPI, Postgres |
| [career-coach](https://github.com/The-Mischief-Department/career-coach) | Career opportunity tracker, ranking and coaching API | FastAPI, Postgres |
| [realtor](https://github.com/The-Mischief-Department/realtor) | Apartment listing tracker and ranker with a shared board | FastAPI, Postgres |
| [researcher](https://github.com/The-Mischief-Department/researcher) | Research assistant that plans, searches and writes cited reports | FastAPI, Postgres |
| [lists](https://github.com/The-Mischief-Department/lists) | Places to try, wish list, gift lists and shopping lists | FastAPI, React |
| [spice-rack](https://github.com/The-Mischief-Department/spice-rack) | Spice and pantry tracker with a kitchen touch-screen mode and grocery list | Node |
| [daily-log](https://github.com/The-Mischief-Department/daily-log) | End-of-day dashboard: meals, to-dos and sprints (data stays in the browser) | static React |
| [pil](https://github.com/The-Mischief-Department/pil) | Instagram research agent (fork of pjpoulose/PIL) | Python, MCP |
| [apartment-twin](https://github.com/The-Mischief-Department/apartment-twin) | 3D apartment digital twin: drag furniture with collision rules, let Claude rearrange it | React, three.js, Node |
| [mischief-mcp](https://github.com/The-Mischief-Department/mischief-mcp) | One read-only MCP server over the apps' HTTP APIs | Python (standard library) |

## Quick start

1. **Pick an app** and open its `docs/GETTING_STARTED.md` (for mischief-mcp and apartment-twin it is in `docs/` too). Each guide starts from a clean machine and lists its prerequisites.
2. **Run it locally.** Most apps start with one command, and several run on SQLite or in the browser with no database at all.
   Example: `lists` is `pip install -e ".[dev]"` then `DEV_USER_EMAIL=you@example.com LISTS_USERS=you@example.com:You python -m lists_app all`.
3. **Docker.** The apps with a database ship a Dockerfile; use your own Postgres (the guides give the exact `docker run` and connection string).
4. **Deploy to k3s.** The `deploy/` manifests use placeholder hostnames (`*.example.com`) and image names; edit them to your domain and registry.
5. **Optional: connect Claude.** [mischief-mcp](https://github.com/The-Mischief-Department/mischief-mcp) gives an MCP client read-only tools over gym, lifeos, career-coach, realtor, researcher, mischief-split and lists. spice-rack and apartment-twin serve their own MCP endpoint.

## Good to know

- **Images are not prebuilt.** Names like `ghcr.io/the-mischief-department/<app>` in manifests are placeholders. Each guide shows how to build and push your own
  (or fork the repo and push a tag: the included GitHub Actions workflow builds multi-arch images into your registry).
- **Optional integrations.** Some apps can talk to other services (a shared Postgres network label, Cloudflare Access for login, other apps in this list, Google Places, AI providers).
  They are all optional; every guide says how to run without them. A few mention services that are not published, such as a university/learning module; ignore those settings.
- **Sample data only.** Anything personal was replaced with invented placeholders (for example apartment-twin ships a made-up apartment).
- **Authentication.** Read each guide's auth section before exposing an app beyond localhost. Several apps trust a login proxy or Cloudflare Access in front of them.

## Contributing

Issues and pull requests are welcome on any repo. Each repo's license is in its `LICENSE` file; forks keep their upstream's notice.
