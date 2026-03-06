---
skill: re-proforma
type: hybrid
triggers:
  - "run a proforma"
  - "analyze this deal"
  - "proforma on [address/deal]"
  - "what does this deal look like"
version: 1.0
scope: SFR / residential (v1)
output: Rendered markdown table in chat
dependencies:
  - context/work.md
  - .claude/rules/real-estate.md
  - .claude/skills/re-proforma/model/structure.md
  - .claude/skills/re-proforma/model/underwriting-conventions.md
---

# RE Proforma Skill

Runs Canyon's real estate proforma at the press of a button. Takes any deal input -- raw listing copy, address + price, email from a wholesaler, verbal description -- and returns a fully structured proforma in Canyon's format using his underwriting conventions.

## How to Invoke

Trigger this skill whenever Canyon:
- Pastes a deal, listing, or property description and wants a proforma
- Asks "what does this deal look like" or "run the numbers"
- Explicitly says "run a proforma on [property]"

## Workflow

1. **Intake** -- Use `intake.md` to extract deal data from whatever format Canyon provides
2. **Structure** -- Use `model/structure.md` to build the proforma in Canyon's layout
3. **Apply conventions** -- Use `model/underwriting-conventions.md` for all default assumptions and thresholds
4. **Output** -- Render as a clean markdown table in chat
5. **Flag** -- Always call out: assumptions made, missing data, go/no-go signal based on Canyon's thresholds

## Deal Types
- v1: SFR / residential (active)
- v2: Multifamily / affordable housing (add to `model/deal-types.md` when ready)
- v3: Commercial renovation / Owner's Rep (add to `model/deal-types.md` when ready)

## Notes
- Always flag assumptions explicitly -- Canyon knows the numbers, don't hide inputs
- Tone: dry, empirical (per `.claude/rules/real-estate.md`)
- If data is missing, ask for it before running -- don't guess on purchase price or renovation cost
