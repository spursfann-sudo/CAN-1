# Deal Data Intake

When Canyon triggers the re-proforma skill, he might provide a deal in any format:
- Raw listing copy or MLS description
- Address + asking price (bare minimum)
- Email from a wholesaler or agent
- Verbal description in chat
- A mix of partial data

## Intake Protocol

### Step 1: Extract what's available
From whatever Canyon provides, pull out:
- Property address
- Property type (SFR, duplex, multifamily, commercial)
- Asking price / purchase price
- Estimated renovation cost (if known)
- Current rents or market rents (if known)
- Square footage, bed/bath
- Year built
- Any financing terms mentioned
- Any seller concessions or deal structure notes

### Step 2: Identify gaps
Before running the proforma, identify what's missing. Required fields:
- Purchase price (must have -- ask if not provided)
- Renovation estimate (must have for fix projects -- ask if not provided)
- Rent or income projection (can estimate from market if not provided, but flag it)

Optional fields (use convention defaults from `underwriting-conventions.md` if missing):
- Vacancy rate, management fee, maintenance reserve, CapEx, financing terms

### Step 3: Confirm or ask
- If purchase price or renovation cost is missing: ask before running
- If rent data is missing: state the market rent assumption being used and flag it
- Never silently fill in numbers Canyon would need to validate

### Step 4: Run the proforma
Once intake is complete, apply `model/structure.md` + `model/underwriting-conventions.md` and render output.
