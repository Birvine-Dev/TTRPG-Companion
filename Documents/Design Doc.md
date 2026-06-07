# TTRPG Companion App — Design Document

**Status:** Draft v0.1 · **Date:** 2026-06-07
**Purpose of this doc:** Capture the full feature vision, the key architectural decisions and their rationale, and a phased build order, so the project stays coherent as it grows.

> Items marked **[CONFIRM]** are decisions made with a sensible default that still need your explicit sign-off. Items marked **[LATER]** are deliberately out of the first releases.

---

## 1. Overview

A web app for a friend group to manage the tabletop RPGs they play (Pathfinder 2e, D&D 5e, and others), across multiple rule systems.

The core problem it solves: existing tools are hard to navigate, and character sheets don't link to the rules. **The heart of this app is a character sheet whose every relevant element links to the rule it depends on**, so that mid-session you can tap "Grapple," read the rule in place, dismiss it, and keep playing — without losing your place or stopping the game.

Everything else (campaigns, GM tools, live tracking) exists to support that core loop.

**Primary use:** in-person sessions, on tablets and laptops, for both prep and at-the-table reference. Session use takes priority where there's tension.

---

## 2. Goals and Non-Goals

### Goals
- Support multiple, structurally different rule systems from one codebase.
- Character sheets with pervasive, low-friction links to rules (overlay-first, with deep-read fallback).
- Campaign management: membership, roles, world content, shared resources.
- Live GM tracking of player state (HP, resources, conditions) during a session.
- A rules library per system with fast keyword search and player bookmarks.

### Non-Goals (deliberately deferred — "later," not "never")
- Virtual tabletop: battlemaps, token movement, grid combat. **[LATER]**
- Encounter builder / combat log as a VTT feature. **[LATER]**
- A validating character *builder* and automated *level-ups*. **[LATER]**
- Full worldbuilding wiki (World Anvil–style interlinked articles, timelines). **[LATER]**
- Dice rolling. **[LATER]**
- Real-time collaborative editing (multiple cursors / live co-edit). **[LATER]**
- Native iOS/Android apps; offline/PWA support. **[LATER]**

---

## 3. Core Architectural Decisions

These are the load-bearing choices. Everything downstream depends on them.

### 3.1 Web app first
Hyperlinking is the whole point, and the web is built for it. Zero install friction (share a URL), instant updates, works on tablets/laptops. A PWA wrap or Capacitor native shell can come later from the *same* codebase. **[LATER: PWA/offline.]**

### 3.2 Data model: relational spine + per-system JSON document
Different systems share almost no structure (PF2e proficiencies vs. 5e spell slots vs. fiction-first Avatar). Rather than a table-per-system (which makes every new system a fresh code project and prevents UI reuse), we use:
- A **relational spine** of shared columns: id, owner, campaign link, name, image, visibility, ruleset.
- A **system-specific JSON document** (Postgres `JSONB`) holding the system's actual guts (stats, gear, abilities), each linkable element carrying a `ruleRef`.

The differences between systems become **data** (definitions + documents), not **schema** (tables + columns). Schema is rigid and costly to change; data is cheap and flexible. This is what makes "add a new system" a config task, not a migration project.

*Tradeoff accepted:* we lose DB-level type/constraint enforcement on the JSON (handled in app-layer validation instead) and cross-cutting queries into the JSON are less natural (addressed in §7 for content that needs filtering).

### 3.3 System definitions drive both the sheet and the linking
Each system has a **definition** with two parts:
1. A **validation schema** (Zod) — validates the JSON document on write and generates the TypeScript type for code. Validation checks *shape and type only* (Strength is a number; a proficiency is one of the allowed ranks), **not build legality**.
2. A **presentation/linking descriptor** — what sections exist, their layout, which fixed fields carry which rule links, and which content types are chosen from which library.

Build the sheet renderer once; drive it from the definition. Every system added inherits sheet rendering and rule-linking for free.

### 3.4 Rules: ingest-and-own
External APIs/datasets are the **upstream source we ingest from**; our own database is what we **serve from at runtime**. A rule tap reads from our DB, never from an external service.

Reasons this is mandatory, not just nicer:
- **Table reliability** — can't have a rule fail to load because a volunteer-run service is down/rate-limiting.
- **Canonical IDs** — we mint our own (`pf2e:spell:fireball`); sheets reference ours, not the source's.
- **Prefetching** — fetch every rule a sheet links to on load, so taps are instant.
- **Hand-authored systems** (Cosmere, Avatar, homebrew) have no API at all and *must* live in our DB. Our DB is the single place that unifies ingested + authored rules under one schema and one ID scheme.

### 3.5 State vs. build separation
A character has two layers:
- **Build** (stable): class, feats, gear list, spells known — the relatively static JSON document. Owned and edited by the player.
- **Session state** (volatile): current/temp HP, resource counters, conditions, temporary items, location. Small, fast-changing, frequently read by the GM.

This split makes GM live-tracking cheap (poll a tiny state payload, not whole sheets), makes state fields easy to query, and gives a clean home to temporary grants and conditions.

### 3.6 Live updates: polling first, SSE later
GM watching player state is read-mostly, one-directional, low-frequency — *not* full real-time co-editing.
- **Phase-1:** polling (re-fetch state every few seconds). Trivial, no special infra, fine at the table.
- **[LATER]:** Server-Sent Events (one-way server→client push) as the clean upgrade.
- **[LATER]:** WebSockets only if we ever do live shared boards.

---

## 4. Tech Stack

| Concern | Choice | Notes |
|---|---|---|
| Language | TypeScript, full-stack | One language front-to-back; shared types; industry-relevant. |
| Database | PostgreSQL | `JSONB` for character documents; built-in full-text search; free/open-source. |
| Validation | Zod | Doubles as per-system definition schema + TS types. |
| Hosting | Persistent-server host (Railway or Render) | Architecture has long-lived (SSE) and background (ingestion) work that serverless makes fiddly. **[CONFIRM]** |
| DB hosting | Managed Postgres (same host, or Neon/Supabase) | **Automated backups are non-negotiable** — losing a character is the unforgivable bug. |
| Auth | Provider (Clerk / Supabase Auth / Auth0 / Firebase) | Hands us email verification, password reset, Google login — deletes the "build a mailing system" task. |
| Image storage | Object storage (S3-compatible) | HeroForge uploads, maps; DB stores only the URL. |
| Frontend | React | — |

**[CONFIRM] Open sub-choice:** Next.js full-stack *vs.* a separate Node/NestJS API + React SPA, both deployed to the persistent-server host. The host choice (§3.6) matters more than this; either framework shape works. Default recommendation: pick whichever you're faster in; lean Next.js on Railway/Render as a persistent Node server for fewer moving parts.

---

## 5. Data Model

### Key entities
- **User / Profile** — account (via auth provider) + public profile (name, characters, campaigns, favourites/bookmarks).
- **Campaign** — name, **ruleset** (locked once characters are attached), owner, world content. Cloneable minus characters.
- **CampaignMember** — (user, campaign, role ∈ {owner, admin, player}).
- **Character** — spine fields (id, owner, name, image, ruleset, optional campaign link, public flag) + **build document** (`JSONB`). Carries its own ruleset so it can exist standalone.
- **CharacterState** — volatile per-character session state (HP, resources, conditions, temp items, location), each entry carrying a **visibility** value (§10).
- **Rule** — canonical_id, system, type, name, **summary**, **body**, source reference, visibility scope (public vs. group-only). Covers both ingested and hand-authored rules.
- **Bookmark / Favourite** — (user → rule). A player's quick-access list.
- **WorldContent / Note** — (campaign, author, markdown body, visibility ∈ {GM-only, party-shared}). NPCs, backstories, worldbuilding.
- **Invite** — (campaign, email, code, role, status: pending/accepted).
- **SystemDefinition** — likely lives in code/config rather than a DB table; the per-system schema + layout + link descriptor.

### Spine vs. document boundary (important)
System-agnostic fields — **name, concept, backstory, image, player notes** — live on the spine (or clearly tagged), *not* buried in the system JSON. This is what lets cross-system cloning (§8) carry a character's identity while dropping its mechanics.

---

## 6. System Definitions

A definition is how a system is taught to the app. It contains:
- **Section layout** — the fixed skeleton (e.g., PF2e: Abilities, Skills, Saves, Feats, Spells, Inventory).
- **Fixed fields** — named, always-present fields (Athletics, Reflex save) with their rule link **baked into the definition**. The player fills the value; the link is simply there.
- **Choosable content types** — feats/spells/gear are picked from the rules library via a search picker; selecting an entry stores its `ruleRef` automatically.
- **Validation schema** (Zod) — shape/type only.
- **Public-profile field flags** — which fields are safe to show to public strangers (per-system, since "class"/"background" are PF2e/5e notions).

**Players never author links.** Fixed fields are pre-linked; chosen content is linked by selection. Incorrect linking is essentially impossible by construction.

**Adding a system** = write a definition + write an ingestion adapter (§7). For closed systems with no data source (Cosmere, Avatar), the definition is a generic/flexible sheet and rules accumulate by hand, scoped to the group.

---

## 7. Rules Library & Ingestion

### Sources
- **D&D 5e** — open SRD via community REST APIs (dnd5eapi.co; Open5e, which also has a search endpoint) and their published datasets. SRD is CC-BY 4.0.
- **Pathfinder 2e** — no clean official REST API; structured data lives as JSON in the Foundry VTT `pf2e` system packs and the Pf2ools dataset. Mechanics under OGL; Paizo trademarks under Community Use / partnership terms (non-commercial + attribution).
- **Cosmere, Avatar Legends, homebrew** — **no open data**. Hand-authored by the group, **scoped to campaign/group visibility, not public** (fan-content terms; don't host official text publicly).

### Pipeline (the ingestion component — a named part of the build)
1. **Source adapter** per source — fetches and understands that source's shape.
2. **Normalize** into one internal target shape.
3. **Mint canonical IDs** and store source references.
4. **Upsert** into the `rules` table.
5. Run as a **scheduled job** (cron-style), or manually on known SRD changes. *No live connection to the source* — it's a periodic offline refresh.

### Care points
- **ID stability** — if a source renames/removes an entry, handle dangling references from sheets and bookmarks gracefully.
- **summary vs. body** — overlay shows a concise reminder (`summary`); full page shows the exhaustive `body`. Many short rules can reuse the body directly.
- **Search** — Postgres full-text search; ample for a rules library at this scale.
- **Filterable content** (bestiary/monsters, spells, items) — promote commonly-filtered fields (level, type/traits, key stats) to real indexed columns, or use JSONB GIN/expression indexes, so GM encounter-building queries ("random level-5 enemy," "high-Athletics creature") are fast. Filterable axes are **per system**.

> **Note on monsters/NPCs:** a stat block is *content* (bestiary data with a canonical ID), not a player-character document. Looking up one NPC's stat is a trivial single-record read; filtering across many is a first-class bestiary feature, handled by the indexing above.

---

## 8. Characters & Sheets

### Freeform sheet (MVP model)
The skeleton is fixed per system; the player fills in values and picks chosen content from the library. The app validates **shape/type**, not **build legality**. A guided UX (clear sections, "+ Add feat" opening the picker, sensible defaults) is still possible — "freeform" refers to not policing legality, not to a bare text box.

### Standalone characters
Characters can exist independently of any campaign and be imported into one. Therefore **a character carries its own ruleset**, chosen at creation ("a PF2e character"). Import requires the campaign's ruleset to match. A character not yet in a campaign is owner-visible (plus public-profile fields if marked public).

### Cloning — two distinct named operations
- **In-system clone** (same ruleset; sequels, pregen pickup, second copy): a deep copy of **spine + full document**. Everything is valid in the destination, so everything is kept.
- **Cross-system clone** (port to a different ruleset): copies **only the system-agnostic spine/story** (name, concept, backstory, image, notes) and starts a **fresh empty document** for the new system. All ruleset-bound data and links are dropped. Must be a clearly-labelled action ("start this character in a new system, keeping only their story").

### Pregens
A pregen is a GM-authored character marked **claimable** in a campaign. "Picking it up" is an in-system clone into the player's ownership. No separate system. (MVP: GM-authored + campaign-scoped; an official-pregen library is **[LATER]**.)

### Builder & level-ups **[LATER]**
A validating builder and level-up assistance are the *same* problem — encoding each system's construction rules. They produce the **same JSON document** the freeform sheet does, so they bolt on later (alongside or replacing freeform), one system at a time, with **zero change to storage**.

---

## 9. Campaigns

- Created tied to a **ruleset**, which **locks once any character is attached**.
- **Clone-minus-characters** — reuse a world for a new group/sequel; copies the campaign + world content, attaches no characters. (Sidesteps the "change ruleset after creation" problem entirely.)
- **World content / notes** — markdown pages (NPCs, backstories, worldbuilding), visibility {GM-only, party-shared}. These are the system-agnostic content that travels on campaign clone.
  - **Scope line:** keep to markdown note pages with a visibility flag for the MVP. Full World Anvil–style wiki (interlinked articles, categories, timelines) is **[LATER]** — otherwise "notes" becomes a second large product.
- **World map** — model "where is this character" as an optional **location field** now; a visual map is **[LATER]** and causes no rework if location is just a field. (Live battlemaps are out — that's the VTT non-goal.)

---

## 10. Permissions Model

### Roles
- **Owner** — everything, including deleting the campaign and transferring ownership.
- **Admin / co-GM** — manage all content and members; sees what the GM sees; **cannot delete the campaign itself or change who owns it**. (Defined as "can't delete/transfer the campaign," *not* "can't delete content" — a co-GM needs to manage content.) **[CONFIRM]**
- **Player** — owns their own character(s).
- **Public stranger** — sees only public-profile fields of characters marked public.

### Character visibility tiers
| Viewer | Sees |
|---|---|
| Owner | Everything on the sheet. |
| GM (of the character's campaign) | Everything **except** the player's private section. |
| Other players in the campaign | Only sections the owner has toggled visible (**hidden by default**). |
| Public strangers | Only public-profile fields of public characters (name, class, background, the common things). |

Section visibility is **per-character state**; the definition only declares what the sections are and flags public-safe fields.

### The write rule (governs all owner/admin powers)
**GMs and admins write to session state; they do not rewrite the player's permanent build.**
- Set a condition → state → **yes**.
- Grant a temporary item/power → state → **yes**.
- Change class / add a permanent feat → build → **no**.

**Permanent loot** is build, not state. Resolve via **grant-and-accept**: GM offers → lands in the player's pending tray → player confirms into inventory. Keeps "the player owns their build" intact. (At-the-table, could simplify to direct-add; default is grant-and-accept.) **[CONFIRM]**

### Per-entry visibility on session state — three values
- **Visible** — player and GM both see it (ordinary condition).
- **Player-hidden** — the player's private space the GM cannot see (planning).
- **GM-masked** — present and active, but shown to the player only as a placeholder ("strange condition") until revealed. **[LATER]**
  - Masking (vs. true invisibility) is the chosen approach: the entry's existence is visible, only its identity is obscured — more fun, and it avoids withholding secret data from the client.

> Visibility is therefore one enum covering both the player's secrets *and* the GM's secrets, in opposite directions.

---

## 11. Live Session Features

- **GM tracking** — poll a small state payload (Phase 2); SSE upgrade **[LATER]**.
- **Temporary grants / conditions** — live in session state; clear on expiry.
- **Notification channel [LATER]** — a *visible* grant pings the player ("you gained X"); a *masked* grant stays silent. Keys off the entry's visibility value.

---

## 12. Invites & Membership

- **Email + code** is the MVP invite. In-app notification is **[LATER]**.
- The code handles the no-account case: invitee signs up, code attaches them to the campaign with the assigned role.
- An invite is to be a **player** of a campaign; the player then creates or imports a matching-ruleset character (or claims a pregen).

---

## 13. Accounts & Auth

- Email + password, plus Google sign-in, all via the auth **provider** (verification, reset handled for us).
- A user's account holds their characters, campaign memberships, and favourites/bookmarks.
- Public profile exposes the "common things"; exact fields **[CONFIRM]** (settled inline).

---

## 14. Hosting, Ops, Cost

- Persistent-server host + managed Postgres + object storage.
- **Backups: mandatory.** Managed Postgres provides automated backups — the real protection against losing characters.
- Near-free at friend-group scale. Confirm current free-tier limits at deploy time (they drift). **[CONFIRM]**

---

## 15. Scope & Phased Roadmap

Build order is chosen so the **core loop ships first and proves the foundation**, then features radiate outward without rework.

### Phase 1 — MVP: the complete linked-sheet loop (one system: PF2e)
- Accounts + public profiles (via auth provider).
- Campaigns tied to a locked ruleset; player/admin roles; email+code invites.
- Freeform PF2e character sheet: section-level visibility (owner / GM / per-section / public), HeroForge image upload, library-picker for chosen content.
- PF2e rules library, ingested from open data; **sheet → rule links** working; overlay viewer (with nested tap-through + back, and a "full page" button); per-player bookmarks.
- **Success criterion:** mid-combat, tap a sheet element → read the rule in an overlay → dismiss → still in place.

### Phase 2 — Live session tooling
- State-vs-build layer; GM tracking via polling; temporary grants/conditions; (SSE + notifications begin here or just after).

### Phase 3 — Prove multi-system
- Add D&D 5e (second ingestion adapter + definition) to validate the engine across systems; cross-system clone.

### Phase 4 — Campaign depth
- World content/notes (markdown, GM-only/party-shared); world-map location field; pregens.

### Phase 5+ — Stretch / [LATER]
- Validating builder + level-up assistance; SSE/notifications hardening + masked conditions; VTT-flavored features (encounter building, maps); closed-system support (Cosmere/Avatar) via generic definition + hand-authored rules; PWA/offline; mobile wrap.

---

## 16. Open Decisions (to confirm)

- **[CONFIRM]** Next.js full-stack vs. Node/NestJS API + React SPA.
- **[CONFIRM]** Persistent-server host pick (Railway vs. Render).
- **[CONFIRM]** Admin permission boundary (default: can manage content + members, cannot delete/transfer the campaign).
- **[CONFIRM]** Permanent items: grant-and-accept (default) vs. GM direct-add.
- **[CONFIRM]** Masked-condition behavior details (does the masked mechanical value live client-side or GM-side only).
- **[CONFIRM]** Exact public-profile field set.

---

## 17. Glossary

- **Spine** — the shared relational columns common to all characters/campaigns regardless of system.
- **Document** — the per-system `JSONB` blob holding a character's system-specific guts.
- **Definition** — a system's schema (Zod) + layout + link descriptor; teaches the app a system.
- **Canonical ID** — our own stable rule identifier (`pf2e:spell:fireball`), referenced by sheets and bookmarks.
- **Ingestion** — the periodic, offline job that pulls source data, normalizes it, and upserts it into our rules table.
- **Build vs. state** — stable character definition vs. volatile session values.
- **`ruleRef`** — a stored canonical ID on a sheet element, making it a link.
- **In-system vs. cross-system clone** — deep copy (keeps mechanics) vs. story-only port (drops mechanics).
