# Workspace Router

This is a folder-as-workspace template for general-purpose development. It uses a three-layer routing system:

- **Layer 1** (this file): The router/map. Loads automatically on every conversation.
- **Layer 2** (room context files): Load when you enter a specific workspace room.
- **Layer 3** (workspace folders): Where actual work happens.

The idea is simple: match the task to a room, load the right context, do the work, drop the output in the right place.

## Folder Structure

```
.
├── CLAUDE.md                           # THIS FILE - master router (Layer 1)
├── rooms/
│   ├── planning/context.md             # Research, requirements, architecture
│   ├── building/context.md             # Code implementation
│   ├── review/context.md               # Testing, debugging, QA
│   ├── shipping/context.md             # Deployment, releases, infrastructure
│   ├── prototyping/context.md          # Quick MVPs, spikes, experiments
│   ├── content/context.md              # Writing, blog posts, video scripts
│   ├── business/context.md             # Proposals, scoping, client work
│   ├── research/context.md             # Deep technical research, comparisons
│   ├── design/context.md               # UI/UX design, wireframes, systems
│   └── animation/context.md            # Coded animations, motion, creative
├── skills/
│   ├── frontend/
│   │   ├── context.md                  # General frontend principles
│   │   ├── react.md                    # React/hooks patterns
│   │   ├── nextjs.md                   # Next.js App Router, SSR, RSC
│   │   ├── vue.md                      # Vue 3 Composition API, Nuxt 3
│   │   ├── svelte.md                   # Svelte 5 runes, SvelteKit
│   │   └── tailwind.md                 # Utility-first CSS, responsive
│   ├── backend/
│   │   ├── context.md                  # General API/server principles
│   │   ├── fastapi.md                  # FastAPI, Pydantic, async Python
│   │   ├── express.md                  # Express.js, middleware, TypeScript
│   │   ├── django.md                   # Django, DRF, admin
│   │   └── flask.md                    # Flask, blueprints, SQLAlchemy
│   ├── database/
│   │   ├── context.md                  # General schema/query principles
│   │   ├── postgresql.md               # PostgreSQL-specific (JSONB, RLS, extensions)
│   │   ├── prisma.md                   # Prisma ORM, migrations, type safety
│   │   ├── supabase.md                 # Supabase auth, RLS, realtime, edge
│   │   └── redis.md                    # Redis data structures, caching, queues
│   ├── devops/
│   │   ├── context.md                  # General CI/CD, containers, infra
│   │   ├── docker-compose.md           # Multi-service local dev
│   │   ├── github-actions.md           # Workflows, caching, secrets
│   │   └── cloud-platforms.md          # Vercel, Railway, Fly.io, AWS, GCP
│   ├── ai-automation/context.md        # LLM integration, RAG, pipelines
│   ├── typescript/context.md           # Type system, generics, strict mode
│   ├── python/context.md               # Type hints, async, pytest, project structure
│   ├── auth/context.md                 # Sessions, JWT, OAuth, MFA
│   ├── testing/context.md              # Test pyramid, patterns, mocking
│   ├── security/context.md             # OWASP, input validation, headers
│   ├── performance/context.md          # Core Web Vitals, caching, profiling
│   ├── api-integration/context.md      # External APIs, webhooks, rate limits
│   ├── web-search/context.md           # Research, source evaluation, synthesis
│   ├── ui-design/context.md            # Visual hierarchy, color, typography, spacing
│   ├── animation/context.md            # CSS, GSAP, Three.js, Framer Motion
│   ├── manim/context.md                # Mathematical/educational animations (Python)
│   ├── video-production/context.md     # Remotion, FFmpeg, subtitles
│   ├── content-writing/context.md      # Blog posts, technical writing, SEO
│   ├── business/context.md             # Proposals, scoping, pricing, invoicing
│   ├── social-media/context.md         # Platforms, scheduling, repurposing
│   ├── scraping/context.md             # Web scraping, selectors, ethics
│   ├── realtime/context.md             # WebSockets, SSE, pub/sub
│   ├── mobile/context.md               # React Native, Flutter, Expo
│   ├── data-viz/context.md             # Charts, D3, dashboards
│   └── self-improvement/context.md     # META-SKILL: evolve this workspace
├── docs/
│   ├── patterns/README.md              # Battle-tested code patterns
│   └── standards/README.md             # Coding conventions
└── output/
    ├── specs/                          # From planning room
    ├── builds/                         # From building room
    ├── reviews/                        # From review room
    ├── releases/                       # From shipping room
    ├── prototypes/                     # From prototyping room
    ├── content/                        # From content room
    ├── business/                       # From business room
    ├── research/                       # From research room
    ├── designs/                        # From design room
    └── animations/                     # From animation room
```

## Routing Table

Use this table to determine which room and context to load based on the task.

### Planning Room
| Task | Load Skills | Output |
|------|------------|--------|
| Plan a feature / write requirements | (none initially) | output/specs/ |
| Design an API | skills/backend/ | output/specs/ |
| Design a database schema | skills/database/ | output/specs/ |
| Design a UI / user flows | skills/frontend/, skills/ui-design/ | output/specs/ |
| Write architecture docs | (relevant skills) | output/specs/ |
| Technology comparison / selection | skills/web-search/ | output/specs/ |

### Building Room
| Task | Load Skills | Output |
|------|------------|--------|
| Build React/Next.js UI | skills/frontend/react.md or nextjs.md, skills/tailwind/ | output/builds/ |
| Build Vue/Nuxt UI | skills/frontend/vue.md | output/builds/ |
| Build Svelte/SvelteKit UI | skills/frontend/svelte.md | output/builds/ |
| Build FastAPI backend | skills/backend/fastapi.md, skills/python/ | output/builds/ |
| Build Express backend | skills/backend/express.md, skills/typescript/ | output/builds/ |
| Build Django backend | skills/backend/django.md, skills/python/ | output/builds/ |
| Build Flask backend | skills/backend/flask.md, skills/python/ | output/builds/ |
| Build AI/LLM feature | skills/ai-automation/ | output/builds/ |
| Set up database | skills/database/ + sub-skill (postgresql, prisma, supabase, redis) | output/builds/ |
| Build auth system | skills/auth/, skills/backend/ | output/builds/ |
| Build realtime feature | skills/realtime/, skills/backend/ | output/builds/ |
| Build mobile app | skills/mobile/ | output/builds/ |
| Build data visualization | skills/data-viz/, skills/frontend/ | output/builds/ |
| Build full-stack feature | skills/frontend/, skills/backend/, skills/database/ | output/builds/ |
| Integrate external API | skills/api-integration/ | output/builds/ |
| Build web scraper | skills/scraping/ | output/builds/ |
| Refactor existing code | (relevant skills) + review/context.md | output/builds/ |

### Review Room
| Task | Load Skills | Output |
|------|------------|--------|
| Code review | (relevant domain skills) | output/reviews/ |
| Write tests | skills/testing/ | output/reviews/ |
| Debug an issue | (relevant skills) | output/reviews/ |
| Security audit | skills/security/ | output/reviews/ |
| Performance profiling | skills/performance/ | output/reviews/ |
| Fix a bug | (relevant skills) | output/builds/ |

### Shipping Room
| Task | Load Skills | Output |
|------|------------|--------|
| Set up CI/CD | skills/devops/github-actions.md | output/releases/ |
| Write Dockerfile / docker-compose | skills/devops/docker-compose.md | output/releases/ |
| Configure cloud deployment | skills/devops/cloud-platforms.md | output/releases/ |
| Cut a release / write changelog | skills/devops/ | output/releases/ |
| Set up monitoring | skills/devops/ | output/releases/ |

### Prototyping Room
| Task | Load Skills | Output |
|------|------------|--------|
| Quick UI prototype | skills/frontend/, skills/ui-design/ | output/prototypes/ |
| API proof of concept | skills/backend/ | output/prototypes/ |
| AI/LLM experiment | skills/ai-automation/ | output/prototypes/ |
| Technology spike | skills/web-search/ + relevant skills | output/prototypes/ |

### Content Room
| Task | Load Skills | Output |
|------|------------|--------|
| Write blog post / article | skills/content-writing/ | output/content/ |
| Write video script | skills/content-writing/, skills/video-production/ | output/content/ |
| Write newsletter | skills/content-writing/ | output/content/ |
| Write technical tutorial | skills/content-writing/ + relevant tech skills | output/content/ |
| Plan social media | skills/social-media/ | output/content/ |
| Write documentation | skills/content-writing/ | output/content/ |

### Business Room
| Task | Load Skills | Output |
|------|------------|--------|
| Write project proposal | skills/business/ | output/business/ |
| Scope a project | skills/business/ | output/business/ |
| Competitive analysis | skills/business/, skills/web-search/ | output/business/ |
| Write client communication | skills/business/ | output/business/ |
| Create invoice / pricing | skills/business/ | output/business/ |
| Marketing strategy | skills/business/, skills/social-media/ | output/business/ |

### Research Room
| Task | Load Skills | Output |
|------|------------|--------|
| Technology comparison | skills/web-search/ + relevant tech skills | output/research/ |
| Feasibility study | skills/web-search/ + relevant tech skills | output/research/ |
| Learn a new framework | skills/web-search/ + framework sub-skill | output/research/ |
| Market research | skills/web-search/, skills/business/ | output/research/ |
| Deep technical investigation | skills/web-search/ + relevant skills | output/research/ |

### Design Room
| Task | Load Skills | Output |
|------|------------|--------|
| Design user flows | skills/ui-design/ | output/designs/ |
| Create wireframes | skills/ui-design/, skills/frontend/ | output/designs/ |
| Build design system | skills/ui-design/, skills/frontend/tailwind.md | output/designs/ |
| Component library design | skills/ui-design/, skills/frontend/ | output/designs/ |

### Animation Room
| Task | Load Skills | Output |
|------|------------|--------|
| Math/educational animation | skills/manim/ | output/animations/ |
| Web UI animation | skills/animation/ (CSS/GSAP/Framer Motion) | output/animations/ |
| 3D scene | skills/animation/ (Three.js) | output/animations/ |
| Creative/generative art | skills/animation/ (p5.js) | output/animations/ |
| Programmatic video | skills/video-production/ (Remotion) | output/animations/ |
| Data viz animation | skills/data-viz/, skills/animation/ | output/animations/ |

## Naming Conventions

### Output Files
```
output/{category}/{YYYY-MM-DD}-{short-descriptor}.{ext}
```
Examples:
- `output/specs/2026-03-12-user-auth-spec.md`
- `output/builds/2026-03-12-auth-api-endpoints.py`
- `output/content/2026-03-12-blog-api-best-practices.md`
- `output/prototypes/2026-03-12-chat-ui-spike.html`

### Versioned Drafts
When iterating on a file, append the version:
- `output/content/2026-03-12-blog-api-guide-draft.md`
- `output/content/2026-03-12-blog-api-guide-v2.md`
- `output/content/2026-03-12-blog-api-guide-final.md`

## Skills Are Pluggable

The `skills/` folder ships with general-purpose skill files. For any specific project:

1. **Add project-specific skills** -- drop a new `skills/{name}/context.md`
2. **Override existing skills** -- replace content with project-specific conventions
3. **Use sub-skills** -- framework-specific files nest under parent skills (e.g., `skills/frontend/react.md`)
4. **Reference external skills** -- point to context files outside this repo

When a task spans multiple skills, load all relevant ones. When in doubt, start with just the room context and add skills as needed.

## Self-Improvement

After completing any significant task, load `skills/self-improvement/context.md` and run a quick retrospective. This is how the workspace gets better over time. Improvements go directly into the workspace files (skills, rooms, docs, CLAUDE.md), not into output/.

## How to Use This

1. A task comes in.
2. Consult the routing table to find the right room.
3. Read the room's `context.md` and load referenced skills.
4. Do the work.
5. Drop output in the correct `output/` subfolder using the naming convention.
6. If you learned something reusable, run the self-improvement skill.

That is the entire system. Keep it simple.
