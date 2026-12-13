# ui

Three Claude skills that work as a set:

| Skill | Use it to | Call it |
|---|---|---|
| **ui-craft** | Design or polish a screen or component: visual hierarchy, work screens and lists on a phone, patterns copied from apps users know, loading, error and empty states, undo, comfortable dark themes, colour and contrast, icons (recognition over recall), motion, right-to-left and multilingual UI, photos, share cards and badge art, light gamification, and the twenty-three habits that make a page look generated | `/ui:ui-craft` |
| **ui-audit** | Review a page, flow or component against WCAG 2.2 AA and UX laws, including work-screen checks on a phone (density, type steps, navigation, home-made controls, slow and failing actions), dark-theme, right-to-left, motion, consistency and generated-look checks, blind repeated review rounds, and a whole-app audit split by area | `/ui:ui-audit` |
| **ui-prototype** | Take an idea to a working, responsive, reviewed prototype and design system, phase by phase, or rework an app already in use, step by step while it stays live | `/ui:ui-prototype` |

A typical flow: `ui-prototype` runs the project, `ui-craft` shapes each screen, `ui-audit` reviews it round after round.

## Works best with

- A browser tool (Claude's built-in browser or Playwright) for rendered audits.
- The Mobbin connector for design references, and a deep-research skill for the research phases of `ui-prototype` (both optional).
