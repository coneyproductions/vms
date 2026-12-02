# Design fidelity and owner UX acceptance — standing release rules

**Authority:** Owner-approved design and owner-approved corrections for Serenade Range / BVM / VMS projects. Applies to future UI work and especially to Market on the Range Issue #172. These rules **supplement**, not replace, `docs/MANUAL-RELEASE-PROTOCOL.md` and its Local → Staging → Production authorization gates.

**Why this exists:** Passing automated tests and installing an exact artifact does **not** establish that the user-facing product matches the design the owner approved. A standalone mockup may look materially different when built within the real WordPress theme, plugins and page structure. Do not describe the two as equivalent without a real comparison.

## 1. Three separate approval gates

1. **Technical GO:** Correct behavior, security, data preservation, accessibility and regression qualification for an exact candidate, in the named environment.
2. **Owner design / UX acceptance:** The owner inspects the **actual installed Local WordPress implementation** in realistic navigation and data context, and explicitly accepts its appearance, layout, content hierarchy and user journey. Existing technical GO does not substitute for this.
3. **Hosted release authorization:** Staging installation and Production installation/public activation remain separate, explicit, exact-artifact, environment-specific approvals under the manual release protocol. Owner UX approval **does not automatically** authorize a hosted deployment, external emails or publishing anything.

Record each status independently: `PASS`, `FAIL`, `PENDING` or `NOT TESTED`. Do not claim “owner accepted” merely because the owner likes part of the concept or automated tests passed.

## 2. Proposal and real-renderer boundary

- Standalone HTML, Swift renders, static design images and detached mockups are **exploratory concept material only**. They may be used early to compare directions; they are **never final proof** of visual fidelity in WordPress.
- Before asking for final design acceptance, the actual candidate must be installed in the **real Local WordPress environment**, with the site's active theme, plugins, actual blocks/templates/shortcodes, menu/header and relevant sample content. Use normal site navigation from the homepage, not a standalone file or an intermediate/deep-linked step.
- If theme/TEC/BVM implementation constraints make an approved proposal impossible or materially different, **disclose the exact limitation before substituting a compromise**. Show and obtain owner approval of the proposed departure. Never quietly change proportions, density, hierarchy, layout mode or component semantics.
- An owner-approved mockup is a reference to **geometry and visual behavior** (layout, scale, compactness, whitespace, image size, typography hierarchy, alignment and responsive arrangement), not merely a palette or vague “style.”
- Reusing BVM visual styling must not turn a **small horizontal recommendation strip** into a **full-size vertical event card rotated sideways**.

## 3. Required evidence: comparison at matching conditions

For a visual change, return **side-by-side comparison** of:
- The actual approved proposal/reference;
- The **actual Local WordPress page/render** after implementation.

Compare at the **same desktop and mobile viewport dimensions**, with equivalent event content, event count, images and text (or disclose mismatches clearly). Include full-page views and relevant closeups. Distinguish genuine browser screenshots from mockups and screenshot compositing. If mobile is browser emulation, label it responsive emulation rather than claiming real-device acceptance.

Document whether each approved design characteristic matches: dimensions/ratios, compactness, layout density, alignment, whitespace, media treatment, CTA location, responsive behavior, event ordering, context-aware labels and navigation. Note any material departure explicitly before asking for approval.

## 4. Owner-oriented acceptance checklist, not “explore freely”

Each UI review request must state, in plain English:
1. **Original owner complaint/request** (quote the owner's wording when useful);
2. **Expected correction** and the specific design reference;
3. **Where to start** from the ordinary Local homepage/menu, in a clean first-time browser session; include returning-user paths when relevant;
4. **Exactly what to click/check**, including mobile, empty-state and same-day scenarios;
5. **Pass / Fail / Notes** for each item;
6. **Known limitations and incomplete work**;
7. **Exact candidate and three distinct statuses** (technical, owner visual acceptance, hosted authorization).

Avoid long status dumps; prioritize a small representative owner journey. Do not require the owner to remember past complaints or infer functionality from a test count.

## 5. Existing accepted UI is a preservation contract

- Preserve features and styling the owner explicitly liked (e.g., BVM custom full-size concert/market cards, original imagery, centered CTAs, slim recommendation treatment where separately approved, separate customer/vendor funnels, concert-only turntable).
- Do not take an approved component's theme as permission to transplant its full layout into a different role.
- Changes must be bounded to the named defect. Before/after and regression evidence must cover neighboring approved components so a fix does not silently unravel an earlier accepted improvement.
- Freeze qualified ZIPs; new source changes require a new immutable exact version/hash, owner visual review and normal release gates. Preserve real applicants, historic consent receipts, transactional mail, unrelated BVM/Agreements/checkout and any current operational activity.

## 6. Specific Issue #172 design-fidelity correction — Local .1756

Owner viewed actual Local `0.6.0-local.20261201.1756` after previously approving stand-alone calendar/cross-promotion concept renderings and found major appearance differences.

**Current disposition:** Local technical qualification reportedly **PASS**; **owner visual fidelity FAIL / not accepted**; **Staging/Production promotion HOLD**. Do not treat this as a dispute over colors or as a reason to redesign already-approved full-size event cards.

### A. “Also happening” cross-promotion

Accepted concept is a **LOW-HEIGHT horizontal recommendation strip**:
- small thumbnail left;
- compact event-type, linked title and date/time in the center;
- small secondary text link on the right;
- subtle border/rounding/shadow;
- **one recommendation occupies full available width yet stays SHORT in height**;
- two recommendations form two balanced, appropriately slim columns.

**Full-width does not mean full-height or full-sized.** The actual .1756 wide block that looks like a regular large event card turned sideways must be changed back toward the approved compact reference. Retain artwork and selective BVM visual identity where it does not change the role/scale of the recommendation. Keep standard full-sized event cards unchanged elsewhere.

### B. All Events Calendar

Approved concept: clean, compact date cells with **🛍️ Market / 🎵 Concert** identifiers, linked title, a separate unbroken time range line, food vendor below concert times (public visibility rules), restrained event-type accent, **no posters inside date cells**. Market and concert on one date must both be easy to see. Responsive/mobile behavior must remain readable and appropriately dense. If month cells cannot fit the details cleanly on mobile, use a clearly accessible day list/agenda; don't hide events.

Owner saw .1756 mobile calendar as an oversized/sparse seven-column month grid with excessive blank space and without the same below-calendar event agenda as the approved proposal. Audit actual TEC template, responsive default and calendar plugin capabilities; reconcile **geometry, usable information density and below-calendar agenda** with the reference. The absence of a synthetic demo concert after cleanup is not by itself a data bug, but **the mismatched layout is an owner-visible design issue**.

### C. Acceptance for corrective Local successor

- Present **actual WordPress desktop AND responsive mobile** implementation against the approved proposal, same viewports and comparable two-event same-day fixture, clearly identifying temporary data and removing it after tests.
- Prove the compact recommendation remains compact, the calendar has both separately discoverable events and expected food-vendor/time detail, the calendar agenda/empty states behave reasonably, and event cards/turntable/menu/registration are unchanged.
- Do not send real mail, publish extra events, alter real vendor data or install on hosted environments. Return new exact candidate and focused technical/preservation evidence, then request **owner UX signoff separately**.

## 7. Permanent baseline policy

The source of truth is the **latest owner-approved versioned design specification**, not whichever environment happens to be running Production. The normal flow is Local implementation and owner acceptance → Staging qualification → Production release with specific approvals. Production can legitimately lag newer Local work. Environment-specific Staging access protection and NOT LIVE banners remain intentional differences.

---
**Tracking:** GitHub Issue #172, plus its earlier guided UX review, approved shared-calendar design and Local .1756 visual rejection. This file establishes review rules; it authorizes no deployment, code modification in hosted environments, live emails, public-event publication or private-data disclosure.
