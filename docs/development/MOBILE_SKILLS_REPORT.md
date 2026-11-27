# Mobile Skills Report

Date: 2026-11-27
Scope: OpenCode skills for the HR platform's React Native + Expo mobile app
(Android and iOS). No application code, dependencies, database schema, or MCP
configuration was changed.

## 1. Environment at the start

| Item | Value |
| --- | --- |
| OpenCode | v2.3.0 |
| Node | v26.13.0 |
| npm | 11.20.0 |
| Project directory | `E:\Code\HR` |
| Project contents | Empty apart from tooling added by this task |
| Git repository | No |
| Global skills | `~/.agents/skills`, 516 directories at the start (531 after this task) |
| Global OpenCode config | `~/.config/opencode/opencode.json`, MCP servers: browse, Roblox_Studio, figma |
| Global AGENTS.md | Present, skills-first policy |
| Project skills before | None |
| Project MCP config | None |

The repository has no mobile app, web app, backend, or `package.json` yet. This
matters for the custom skills: they encode the intended stack and engineering
rules from the brief, not conventions discovered in existing code. Section 8
lists what must be re-checked once the app exists.

## 2. Research methodology

1. **Inventory first.** Listed installed global skills, read the lock file to
   establish provenance and commits, and confirmed which Expo skills were
   already present and current.
2. **Source review.** Read the official Expo skills repository tree, all 23
   published `SKILL.md` files, plus the 2 experimental and 1 internal skill, and
   the installation documentation. Read the OpenCode skills discovery
   documentation for V2.
3. **Catalog screening.** Used the skills.sh CLI (`skills@1.9.1`) to search the
   ecosystem for React Native, Expo, testing, security, offline sync, and
   TanStack Query candidates. Screened roughly 80 results.
4. **Deep evaluation.** For each shortlisted skill: repository metadata (stars,
   last push, license, archive status), the actual `SKILL.md` body, referenced
   files, dependency on other skills or paid products, and scan for suspicious
   install behavior.
5. **Command inspection.** Downloaded and read the `skills` CLI tarball before
   running it. Confirmed the OpenCode target directory (`.agents/skills`),
   telemetry behavior, and that `--skill '*'` reads the repository tree rather
   than the stale catalog index.
6. **Isolated test.** Ran the official wildcard install in a temporary
   directory, counted the result, inspected a sample, then deleted it.
7. **Selective global install.** Installed only missing, relevant skills, with
   `-g --copy` so they are available in every project and avoid Windows symlink
   issues.
8. **Verification.** Checked file presence, frontmatter, name collisions,
   OpenCode registration through the local API, skill health, and global
   integrity.

## 3. Sources reviewed

| Source | What it provided | Status |
| --- | --- | --- |
| https://github.com/expo/skills | Official Expo/EAS skills | Active, MIT, 4,247 stars, last push 2026-11-26 |
| https://docs.expo.dev/ | API and platform behavior | Official documentation |
| https://opencode.ai/docs/skills | Skill discovery paths and precedence | Official OpenCode V2 docs |
| https://skills.sh/ and the `skills` CLI | Catalog search and install tooling | Active; catalog has stale entries (see 7.3) |
| https://github.com/callstackincubator/agent-skills | React Native engineering skills | Active, MIT, 1,723 stars |
| https://github.com/callstack/react-native-testing-library | RNTL testing skill | Active, MIT, 3,430 stars |
| https://github.com/software-mansion/argent | RN simulator workflow skills | Active, Apache-2.0; product-coupled |
| https://github.com/software-mansion-labs/skills | Software Mansion skills | Active; name collision on best-practices |
| https://github.com/wshobson/agents | General agent skill collection | Active, 42,958 stars; thin RN content |
| https://github.com/tanstack-skills/tanstack-skills | Unofficial TanStack Query skill | Small, unofficial |
| https://github.com/deckardger/tanstack-agent-skills | TanStack Query rules | Small, unofficial |
| https://github.com/community-access/accessibility-agents | Mobile accessibility | Active; multi-skill dependency |
| https://github.com/powersync-ja/agent-skills | Offline sync | Official to PowerSync only |
| https://github.com/clerk/skills | Expo auth | Vendor-specific |
| https://github.com/auth0/agent-skills | Expo auth | Vendor-specific |
| https://github.com/limrun-inc/skills | Maestro testing | Product-coupled |
| https://github.com/tovimx/maestro-mobile-testing-skill | Maestro patterns | Single author, 28 stars |
| https://github.com/mattpocock/skills | TypeScript module boundaries | In-progress skill |

Additional catalog entries appeared in search results (sickn33, agents-inc,
pluginagentmarketplace, maheikotrindade, and others). They were not installed:
low install counts, no maintenance signal, and no way to verify the claims in
their descriptions.

## 4. Skills installed

All 15 skills are installed globally under
`C:\Users\Administrator\.agents\skills`, so every OpenCode project can use them.
The HR repository keeps only this report.

### 4.1 Official Expo skills (6)

Source: `expo/skills`, commit `3353595`, path `plugins/expo/skills/*`, MIT.
Installed globally with the official CLI to `~/.agents/skills`.

| Skill | Why it is here |
| --- | --- |
| `expo-dev-client` | Development builds for native modules, internal distribution |
| `expo-ui` | Real SwiftUI / Jetpack Compose components for forms, sheets, pickers |
| `expo-dom` | Reuse web code inside native while the HR web app exists |
| `expo-examples` | Canonical integrations (SQLite, notifications, maps, auth) |
| `eas-update-insights` | OTA rollout health, crash and adoption signals |
| `eas-observe` | Startup and interaction performance for the app |

The other 16 official Expo skills were already installed globally at the same
commit and remain the shared baseline: `expo-overview`,
`expo-project-structure`, `expo-router`, `expo-native-ui`,
`expo-design-system`, `expo-animation`, `expo-data-fetching`, `expo-module`,
`expo-upgrade`, `expo-web-to-native`, `expo-brownfield`, `eas-app-stores`,
`eas-hosting`, `eas-simulator`, `eas-update`, `eas-workflows`.

That gives 22 of the 23 published Expo skills for this project. The only one
not installed is `expo-app-clip`, which is not an HR requirement. The two
experimental skills in section 7.1 are not part of that 23.

### 4.2 Ecosystem skill (1)

| Skill | Source | Why |
| --- | --- | --- |
| `react-native-testing` | `callstack/react-native-testing-library`, MIT, commit recorded in the global skill lock | Maintained by the RNTL authors; covers v13 and v14 query, matcher, and async rules |

### 4.3 Custom HR skills (8)

Location: `~/.agents/skills` (installed globally at the user's request; the
project folder holds only this report). These are hand-written, reviewed, and
not tracked by the skills CLI lock file.

| Skill | Covers |
| --- | --- |
| `hr-mobile-architecture` | Module layout, employee self-service surfaces, state ownership, role-based navigation, TypeScript rules |
| `hr-mobile-api-integration` | HTTP client, token refresh, error taxonomy, TanStack Query conventions, pagination, uploads |
| `hr-mobile-offline-sync` | Offline scope, outbox schema, replay, conflict handling, cache persistence, purge on logout |
| `hr-mobile-attendance` | Clock-in flow, GPS accuracy, geofencing, permissions, mock-location signals, offline clock-in |
| `hr-mobile-leave-approvals` | Leave balances and requests, approval inbox, concurrent decisions, audit, deep-link entry |
| `hr-mobile-platform-features` | Push, deep links, camera, files, background tasks, permission handling |
| `hr-mobile-security` | Secure storage, sessions, biometrics, transport, payroll protection, MASVS, privacy |
| `hr-mobile-testing` | Jest, RNTL, MSW, Maestro, device matrix, release regression checklist |

Reference files:

- `hr-mobile-api-integration/references/error-taxonomy.md`
- `hr-mobile-security/references/masvs-checklist.md`
- `hr-mobile-testing/references/maestro-flows.md`

Each skill states its purpose, when to use it, standards, implementation
guidance, security notes, testing expectations, and the official documentation
it depends on. None duplicates an Expo skill; each points to the Expo skill that
owns framework behavior.

## 5. The official Expo install command

Command tested:

```bash
npx skills@latest add expo/skills --skill '*' --agent opencode
```

Result in a temporary directory:

- Installed **26** skills, not 23.
- Included `expo-mascot` and `expo-migrate-module` from
  `plugins/expo-experiments`, and `expo-skill-eval` from the repository's
  internal `.claude/skills`.
- Wrote `skills-lock.json` and copied files to `.agents/skills`.
- Printed: "Review skills before use; they run with full agent permissions."
- A later `skills check` printed: "failed to initialize Git submodules;
  installed skills may be incomplete." The only submodule is `eval-harness`,
  used by `expo-skill-eval`. None of the installed skills depend on it, and all
  relative references in the seven installed skills resolve.

Conclusion: the command works and OpenCode discovers the result, but `'*'` is
broader than the published skill list. Explicit `--skill` names are safer for a
production repository.

The CLI writes global OpenCode skills to `~/.agents/skills` in this
environment. OpenCode discovers that directory for every project, along with
`~/.config/opencode/skills`. Both the 7 CLI-installed skills and the 8 custom HR
skills now live in `~/.agents/skills`, so no project-level copy remains.

## 6. Verification results

| Check | Result |
| --- | --- |
| All 15 new `SKILL.md` files exist | Pass |
| Frontmatter `name` matches directory | Pass, 8/8 custom |
| Descriptions present | Pass, 15/15 |
| Name collisions across the global set | None (531 directories, 0 duplicate names) |
| OpenCode registration | Pass: `/api/skill` for `E:\Code\HR` returns 533 skills, including all 15 |
| Global skills listed by CLI | Pass: all 7 CLI-installed skills listed under `~` |
| Skill health | `skill-doctor.mjs`: "all clean", 0 without description |
| Existing global skills preserved | Pass: the original 516 directories are untouched; 15 added, none overwritten |
| Project folder cleaned | Pass: only `docs/development/MOBILE_SKILLS_REPORT.md` remains |
| Relative reference files present | Pass for all 7 CLI-installed skills |
| Existing MCP configuration | Unchanged |
| Application code or dependencies changed | None |

Commands used:

```powershell
opencode api get "/api/skill?location%5Bdirectory%5D=E%3A%5CCode%5CHR"
npx skills@latest list -g
node ~/.config/opencode/scripts/skill-doctor.mjs
```

The `skills check` submodule warning from the earlier project-scope test is a
warning, not a failure. It does not affect the installed skills.

## 7. Skills intentionally excluded

### 7.1 Relevance or quality

| Candidate | Source | Reason |
| --- | --- | --- |
| `expo-app-clip` | expo/skills | iOS App Clip is not an HR requirement |
| `argent-react-native-*` (3 skills) | software-mansion/argent | Skills drive the Argent MCP server, which is not installed and must not replace existing MCP servers |
| `react-native-architecture` | wshobson/agents | 3.5 KB, generic quick-start content; the custom architecture skill is more specific |
| `tanstack-query` | tanstack-skills, deckardger | Unofficial, thin (4.8 KB rules list); `expo-data-fetching` already covers React Query, and the custom API skill pins project conventions |
| `mobile-accessibility` | community-access | Sets `disable-model-invocation: true`, outputs only JSON, and hands off to sibling skills that were not installed; would be a broken partial install |
| `limrun-maestro-testing` | limrun-inc | Requires the Limrun cloud simulator CLI; not a general Maestro skill |
| `powersync` | powersync-ja | Official only for PowerSync, which is not the chosen sync layer |
| `clerk-expo` | clerk/skills | Auth provider not chosen; vendor lock-in decision belongs to the project |
| `auth0-react-native` | auth0/agent-skills | Same reason; the catalog entry also had no matching `SKILL.md` in the repository tree at review time |
| `setup-ts-deep-modules` | mattpocock/skills | Marked in-progress and installs dependency-cruiser, a tooling decision not yet made |
| `react-native-best-practices` | software-mansion-labs | Name collides with the installed Callstack skill; two skills with one name cause unpredictable selection |
| `expo-tailwind-setup` | listed on skills.sh | No longer exists in the Expo repository; the catalog index is stale |
| `expo-mascot`, `expo-migrate-module`, `expo-skill-eval` | expo/skills | Experimental or repository-internal; installed only by the wildcard test, then discarded |

### 7.2 Catalog accuracy findings

- skills.sh lists `expo-tailwind-setup`, `expo-deployment`, `expo-cicd-workflows`,
  and `upgrading-expo`. The current repository publishes `expo-ui`, `expo-upgrade`,
  `eas-app-stores`, and `eas-workflows` instead. The install CLI reads the
  repository, so it installs the correct current names; the catalog text is out
  of date.
- The skills.sh mobile topic page describes skills named `building-native-ui`
  and `native-data-fetching`. Those names do not exist in `expo/skills`; the
  real names are `expo-native-ui` and `expo-data-fetching`. Descriptions on the
  catalog page should not be used as evidence of what a skill contains.

### 7.3 Existing skills flagged for review

These were preserved, not modified:

- `react-native-dev` comes from `MiniMax-AI/skills`. The content is broad and
  reasonable, but the publisher has no track record for React Native tooling.
  Treat it as secondary to the Expo and Callstack skills.
- `typescript-advanced-types` has no commit recorded in the global lock file,
  so `skills update` cannot verify its provenance.
- Several installed skills set `disable-model-invocation: true`. That is a
  Claude Code convention; confirm the intended behavior in OpenCode before
  relying on automatic selection.

## 8. Risks and limits

1. **No application code exists.** The custom skills describe a target
   architecture, not a discovered one. Once the app is scaffolded, reconcile the
   directory layout, endpoint shapes, and policy values with the real code and
   backend contract.
2. **Business rules are placeholders.** Geofence radius, accuracy threshold,
   grace period, and offline scope must come from the backend. The skills say so
   explicitly rather than inventing values.
3. **SDK drift.** Expo changes APIs between SDKs. The skills instruct agents to
   read the SDK version from `package.json` and use the installed Expo skills
   for version-specific behavior. Re-check after any SDK upgrade.
4. **Vendor decisions are open.** Auth (Clerk, Auth0, custom), offline sync
   (custom outbox, PowerSync), and crash reporting are not chosen. Vendor skills
   were deliberately not installed.
5. **Global scope.** All 15 skills are available in every project, not only
   HR. That is the intended setup, but it means unrelated projects will see the
   HR skills too. Update them with `skills update -g`.

## 9. Remaining recommendations

1. Scaffold the app with the Expo agent CLI, then update
   `hr-mobile-architecture` to match the real tree instead of the proposed one.
2. Replace placeholder policy values in `hr-mobile-attendance` and
   `hr-mobile-offline-sync` with the backend contract as soon as it exists.
3. Add a short mobile section to the project `AGENTS.md` that points at these
   skills and states the package manager, Node version, and test commands.
4. Choose the auth provider before installing a vendor skill. If Clerk is
   selected, `clerk/skills@clerk-expo` is the credible candidate.
5. If simulator automation is needed, evaluate the Argent MCP server as a
   separate, explicit decision. It is not installed and no MCP configuration was
   changed.
6. Wire `npx skills check -g` into a periodic maintenance job to detect upstream
   changes, and `node ~/.config/opencode/scripts/skill-doctor.mjs` after any bulk
   update.
7. Revisit `expo-app-clip` only if the product adds a lightweight iOS entry
   point for clock-in.
8. Review the two flagged existing skills (`react-native-dev`,
   `typescript-advanced-types`) and decide whether to keep, replace, or pin them.

## 10. Summary

| Metric | Count |
| --- | --- |
| Repositories assessed | 15 |
| Candidate skills assessed (SKILL.md read) | 46 |
| Skills installed | 15 |
| Official Expo skills installed here | 6 |
| Ecosystem skills installed here | 1 |
| Custom HR skills created | 8 |
| Skills available in this project after the task | 533 |
| Global skill directories | 531 (516 existing + 15 added, no duplicates) |
| Installation failures | 0; 1 non-blocking submodule warning |

Install locations:

- `C:\Users\Administrator\.agents\skills` — all 15 new skills (7 CLI-managed,
  8 custom), alongside the existing global baseline
- `E:\Code\HR\docs\development\MOBILE_SKILLS_REPORT.md` — this report; the only
  file added to the project
