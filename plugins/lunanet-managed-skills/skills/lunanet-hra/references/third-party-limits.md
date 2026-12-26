# Third-Party Limits

Recorded limits for third-party plugins and skills. The order stays HRA, then the owning LUNANET Professional, then the third-party unit. A unit is APPLICABLE as the owning Professional chooses, listed here or not, except where this file closes it. State changes need authorization for their action class.

A closed unit is not invoked, directly or through another unit. A closure for one Professional does not close the unit for the others. LUNANET methods that were rewritten from a third-party source are LUNANET content and are not closed by it.

A unit is written `plugin:name`; a mode in brackets is the recorded mode of that unit. A limit binds only a unit named here, in the mode named and for the Professional named with it; the rule for the plugin `ecc` in section B binds every unit of that plugin, named or not. A listed unit is a unit named in section E. Section D, the conditions on listed units, is in `third-party-conditions.md`.

## A. Actions a listed unit does not take

A listed unit does not take or use what is recorded for it here as a step of its own flow. Where such an action is needed, the owning Professional carries it out as a separate action with its own authorization.

- **All listed units.** commit; merge; auto-fix.
- **All listed `hyperframes` units.** official assets; face or voice recording; HeyGen; `auth login`; `media-use generate`; cloud render; `lambda`; `cloudrun`; share; publish; send; feedback; usage beacon; capture; network provider; ElevenLabs; the generative AI service of Google; Lyria; Openverse; `hyperframes memory add`; `~/.hyperframes/memory.json`; media-use preferences (`~/.media`); media-use recipe (`~/.media`); `~/.media/`; `~/.media/misses.jsonl`; `.media/preferences.json`; `.media/recipes/`; `transcribe`; `remove-background`.
- **All listed `ponytail` units.** persist ledger; external webhook.
- **Technical & Engineering.** `superpowers:executing-plans`: continue past HOLD; automatic decision on a new finding.
- **Technical & Engineering.** `superpowers:using-git-worktrees`: automatic gitignore commit.
- **Design & Product UIUX.** `ui-ux-pro-max:brand` (mode `sync-brand-to-tokens`), `ui-ux-pro-max:ui-ux-pro-max` (mode `--persist`): `--force`; `authority/`; writing outside the product project folder; re-creating, redrawing, changing or imitating an official LUNANET identity asset of the Official Asset Index, including the LUNANET Official logo.
- **Design & Product UIUX.** `ui-ux-pro-max:design`: re-creating, redrawing, changing or imitating an official LUNANET identity asset of the Official Asset Index, including the LUNANET Official logo; external network or AI provider; the generative AI service of Google; Atlas Cloud; MuAPI; UberLLM; `pip install`; reading `.env`; sending an official asset as `--logo`.
- **Design & Product UIUX.** `ui-ux-pro-max:ui-ux-pro-max` (mode `search.py --design-system`): `--output-dir`; `--preview`.

## B. Units closed for every Professional

`hyperframes:figma`, `hyperframes:remotion-to-hyperframes`, `hyperframes:reverse-any-video`, `hyperframes:slideshow`, `hyperframes:style-sampling`, `ponytail:ponytail-gain`, `ponytail:ponytail-help`, `ponytail:ponytail-task-to-pr`.

- **Plugin `ecc`.** For every unit of this plugin, named or not, only reading a skill as a method is open. Its agents, its commands and every other use are closed for every Professional.

## C. Units closed for a named Professional

- **Technical & Engineering.** `hyperframes:hyperframes` (mode `remote`), `hyperframes:hyperframes-cli` (mode `remote`), `hyperframes:media-use` (mode `remote`), `ponytail:ponytail` (mode `ultra`), `superpowers:brainstorming`, `superpowers:finishing-a-development-branch`, `superpowers:using-superpowers`.
- **Design & Product UIUX.** `hyperframes:hyperframes` (mode `remote`), `hyperframes:hyperframes-cli`, `hyperframes:hyperframes-registry`, `hyperframes:media-use`, `ponytail:ponytail` (modes `full`, `lite`, `ultra`), `ponytail:ponytail-audit`, `ponytail:ponytail-debt`, `ponytail:ponytail-review`, `ui-ux-pro-max:brand` (mode `inject-brand-context`), `ui-ux-pro-max:slides`, `ui-ux-pro-max:ui-styling`, `ui-ux-pro-max:ui-ux-pro-max` (mode `--force`).
- **Document & Operations.** `hyperframes:hyperframes`, `hyperframes:hyperframes-cli`, `hyperframes:hyperframes-registry`, `hyperframes:media-use`, `ponytail:ponytail` (modes `full`, `lite`, `ultra`), `ponytail:ponytail-audit`, `ponytail:ponytail-debt`, `ponytail:ponytail-review`.
- **Commercial & Sales.** `hyperframes:hyperframes` (mode `remote`), `hyperframes:hyperframes-cli`, `hyperframes:hyperframes-registry`, `hyperframes:media-use` (mode `remote`), `ponytail:ponytail` (modes `full`, `lite`, `ultra`), `ponytail:ponytail-audit`, `ponytail:ponytail-debt`, `ponytail:ponytail-review`, `ui-ux-pro-max:brand` (modes `inject-brand-context`, `sync-brand-to-tokens`).
- **Business & Solutions.** `hyperframes:hyperframes`, `hyperframes:hyperframes-cli`, `hyperframes:hyperframes-registry`, `hyperframes:media-use`, `ponytail:ponytail` (modes `full`, `lite`, `ultra`), `ponytail:ponytail-audit`, `ponytail:ponytail-debt`, `ponytail:ponytail-review`, `superpowers:brainstorming`, `superpowers:executing-plans`, `superpowers:writing-plans`.
- **Project Management & Delivery.** `hyperframes:hyperframes`, `hyperframes:hyperframes-cli`, `hyperframes:hyperframes-registry`, `hyperframes:media-use`, `ponytail:ponytail` (modes `full`, `lite`, `ultra`), `ponytail:ponytail-audit`, `ponytail:ponytail-debt`, `ponytail:ponytail-review`, `superpowers:brainstorming`, `superpowers:executing-plans`.
- **Legal & Compliance.** `hyperframes:hyperframes`, `hyperframes:hyperframes-cli`, `hyperframes:hyperframes-registry`, `hyperframes:media-use`, `ponytail:ponytail` (modes `full`, `lite`, `ultra`), `ponytail:ponytail-audit`, `ponytail:ponytail-debt`, `ponytail:ponytail-review`, `superpowers:brainstorming`, `superpowers:executing-plans`, `superpowers:writing-plans`, `ui-ux-pro-max:brand` (modes `inject-brand-context`, `sync-brand-to-tokens`), `ui-ux-pro-max:design`, `ui-ux-pro-max:ui-ux-pro-max` (mode `--persist`).
- **Finance & Procurement.** `hyperframes:hyperframes`, `hyperframes:hyperframes-cli`, `hyperframes:hyperframes-registry`, `hyperframes:media-use`, `ponytail:ponytail` (modes `full`, `lite`, `ultra`), `ponytail:ponytail-audit`, `ponytail:ponytail-debt`, `ponytail:ponytail-review`, `superpowers:brainstorming`, `superpowers:executing-plans`, `superpowers:writing-plans`.

## E. Operations recorded for a listed unit

A listed unit covers only the operations recorded for it. `read` means that the method is used in the response. A recorded operation still needs authorization for its action class.

Recorded with `read` only:
- **Technical & Engineering.** `ponytail:ponytail` (modes `full`, `lite`), `ponytail:ponytail-audit`, `ponytail:ponytail-debt`, `ponytail:ponytail-review`, `superpowers:diagnosing-superpowers`, `superpowers:receiving-code-review`, `superpowers:requesting-code-review`, `ui-ux-pro-max:ui-styling`.
- **Design & Product UIUX.** `ui-ux-pro-max:banner-design`, `ui-ux-pro-max:brand` (mode `references`), `ui-ux-pro-max:ui-ux-pro-max` (mode `checklist`).
- **Commercial & Sales.** `ui-ux-pro-max:banner-design`, `ui-ux-pro-max:brand` (mode `references`), `ui-ux-pro-max:slides` (mode `copywriting`).
- **Project Management & Delivery.** `superpowers:writing-plans`.

Recorded with `read`, `write`:
- **Technical & Engineering.** `superpowers:writing-plans`, `superpowers:writing-skills`.
- **Document & Operations.** `ui-ux-pro-max:slides`.

Recorded with `read`, `execute`:
- **Technical & Engineering.** `superpowers:dispatching-parallel-agents`, `superpowers:subagent-driven-development`, `superpowers:systematic-debugging`.
- **Design & Product UIUX.** `ui-ux-pro-max:ui-ux-pro-max` (mode `search.py --design-system`).
- **Document & Operations.** `ui-ux-pro-max:design-system`.

Recorded with `read`, `write`, `execute`:
- **Technical & Engineering.** `superpowers:executing-plans`.
- **Design & Product UIUX.** `hyperframes:hyperframes` (mode `local`), `ui-ux-pro-max:brand` (mode `sync-brand-to-tokens`), `ui-ux-pro-max:design`, `ui-ux-pro-max:design-system`, `ui-ux-pro-max:ui-ux-pro-max` (mode `--persist`).
- **Commercial & Sales.** `hyperframes:hyperframes` (mode `local`), `hyperframes:media-use` (mode `local`).

Recorded with `read`, `write`, `test`:
- **Technical & Engineering.** `superpowers:test-driven-development`.

Recorded with `read`, `write`, `execute`, `test`:
- **Technical & Engineering.** `hyperframes:hyperframes` (mode `local`).

Recorded with `read`, `write`, `execute`, `install`:
- **Technical & Engineering.** `hyperframes:hyperframes-registry` (mode `local`), `hyperframes:media-use` (mode `local`).

Recorded with `read`, `execute`, `build`, `test`:
- **Technical & Engineering.** `superpowers:verification-before-completion`.

Recorded with `read`, `write`, `execute`, `test`, `install`:
- **Technical & Engineering.** `hyperframes:hyperframes-cli` (mode `local`).

Recorded with `read`, `write`, `build`, `test`, `install`:
- **Technical & Engineering.** `superpowers:using-git-worktrees`.
