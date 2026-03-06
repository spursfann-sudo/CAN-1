# Decision Log

Append-only. When a meaningful decision is made, log it here.

Format: [YYYY-MM-DD] DECISION: ... | REASONING: ... | CONTEXT: ...

---

[2026-03-05] DECISION: Adopted two-type skill framework (encoded_preference / capability_uplift / hybrid) with encoded_preference as the primary long-term strategy | REASONING: Encoded preferences compound over time -- every output reflects Canyon's frameworks without re-prompting. Capability uplift goes stale; encoded preference is stable. | CONTEXT: Skills architecture planning session.

[2026-03-05] DECISION: Skills managed via REGISTRY.md in .claude/skills/, not inline in CLAUDE.md or Notion | REASONING: Keeps CLAUDE.md clean; file-based is faster than a Notion dependency for now; can sync to Notion later once MCP is connected. | CONTEXT: Skills architecture planning session.

[2026-03-05] DECISION: re-proforma v1 scoped to SFR/residential; chat markdown output; multifamily and commercial are v2/v3 | REASONING: SFR is Canyon's most active deal type right now. Scope creep on v1 delays the encoded preference from being built. | CONTEXT: Skills architecture planning session.

[2026-03-05] DECISION: re-proforma build blocked until Canyon shares his existing proforma model | REASONING: The skill's value is encoding HIS model. Building without his input produces a generic proforma he'd replace anyway. | CONTEXT: Skills architecture planning session.
