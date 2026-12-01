
Sitecore XP MVC to headless/SaaS migration (such as **Sitecore XM Cloud** or **SitecoreAI** headless architectures) is actually one of the strongest real-world use cases for the spec-driven AI workflow shown in [sc-spec-driven-development-files](https://github.com/JeffreyLn/sc-spec-driven-development-files).

Legacy Sitecore migrations fail most often when AI agents try to "translate" Razor `.cshtml` files and C# controllers one-by-one without architectural guardrails. By establishing a **Constitution** (`mission.md`, `tech-stack.md`, `roadmap.md`) and using **Feature Specifications** (`requirements.md`, `plan.md`, `validation.md`), you prevent the AI from hallucinating legacy Sitecore APIs or leaking server-side MVC patterns into a modern Next.js/React frontend.

---

### 1. Establish Your Migration "Constitution" (`specs/`)

Mirroring [Video05_Creating_the_Constitution](https://github.com/JeffreyLn/sc-spec-driven-development-files/tree/main/Video05_Creating_the_Constitution), create three foundational markdown files in your repository root before migrating a single component:

* **`specs/mission.md` (Migration Boundaries & Rules):**
* Define what is migrating vs. being retired (e.g., *Migrating: Rendering components, datasource templates, Experience Editor/Pages compatibility. Retiring: Legacy `Sitecore.Context` calls, server-side sessions, custom MVC pipelines*).
* Set non-negotiables like WCAG accessibility compliance, Core Web Vitals targets, and multi-site/multi-language routing rules.


* **`specs/tech-stack.md` (Target Architecture):**
* Explicitly lock the AI onto the target stack so it doesn't write legacy C#/.NET Framework code: e.g., **Next.js (App Router or Pages Router)**, **TypeScript**, **Sitecore Content SDK / JSS**, **GraphQL Edge API**, **Tailwind CSS**, and **Sitecore Serialization (SCS)**.


* **`specs/roadmap.md` (Incremental Migration Phases):**
* Break the migration into small, verifiable slices rather than a "big bang" rewrite:
1. *Phase 1:* Serialization & GraphQL schema mapping.
2. *Phase 2:* Global layout, header, footer, and navigation.
3. *Phase 3:* Core atomic components (Hero, Rich Text, Promo Cards).
4. *Phase 4:* Complex interactive components (Search, Forms, Personalization).





---

### 2. Map Legacy MVC Components to Feature Specs

Instead of feeding raw `.cshtml` views directly into an agent and saying *"convert this to React,"* run each legacy component through the folder-per-feature pattern shown in `Video06`–`Video09` (e.g., `specs/2026-12-01-hero-banner/`):

* **`requirements.md` (Extracted from Legacy MVC):**
* Have the AI analyze the legacy `.cshtml` view, `.cs` Controller, and Sitecore Template `.yml` file to document **what the component does**, not *how* MVC rendered it.
* Capture: Template fields (`Title`, `BackgroundImage`, `CTA`), datasource rules, placeholder restrictions, and conditional rendering logic.


* **`plan.md` (Target Headless Implementation):**
* Specify the exact TypeScript interfaces, GraphQL query fragments, Next.js component structure, and Sitecore Pages / Experience Editor field-editing wrappers (`<Text>`, `<Image>`, `<Link>`).


* **`validation.md` (Parity & Visual Acceptance Criteria):**
* Define test cases for Storybook/Vitest, null/empty datasource field handling (critical so Sitecore Pages doesn't crash when an author adds a blank component), and visual parity checks against the legacy XP site.



---

### 3. Adaptations Specific to Sitecore XP MVC

To get the highest accuracy from this repo's workflow on a Sitecore codebase, add two Sitecore-specific practices:

1. **Include Legacy Artifacts in Context (Read-Only):** Point the agent to both your legacy XP solution (Views, Controllers, `App_Config` patches, serialized items) and your new headless repo during the `requirements.md` drafting phase so it accurately extracts business logic hidden inside C# controllers or GlassMapper models.
2. **Enforce `AskUserQuestion` Before Writing Code (Prompt 2 pattern):** Sitecore XP MVC projects often hide complex logic in custom pipelines, Coveo/Solr search providers, or third-party integrations. Instructing the agent to pause and ask clarifying questions before generating `plan.md` stops it from guessing how legacy backend integrations should be re-architected in the cloud.
