# Scenario catalogue

Risk is rated High, Medium or Low. Expected results must be checked against the current AEMO specifications.

| ID | Scenario | Risk | Layer | Tags | Why |
|---|---|---|---|---|---|
| NMI-01 | Valid NMI with correct checksum is accepted | High | Unit | smoke | Confirms valid customer identifiers are not wrongly rejected. |
| NMI-02 | NMI with one wrong checksum digit is rejected | High | Unit | regression | Prevents invalid identifiers from being accepted and misattributing reads. |
| NMI-03 | Wrong length or illegal characters are rejected | High | Unit | regression | Blocks malformed identifiers before they can corrupt validation or downstream processing. |
| NMI-04 | Lowercase or padded input is handled consistently | Low | Unit | regression | Ensures normalization or rejection is predictable for common input variations. |
| FILE-01 | Well-formed NEM12 file (header, one NMI block, end record) is accepted | High | Unit, UI | smoke | Verifies the basic supported file structure can be parsed and used successfully. |
| FILE-02 | Missing end-of-file record is flagged | High | Unit | regression | Detects truncated or structurally incomplete files instead of treating them as complete. |
| FILE-03 | Missing header record is flagged | High | Unit | regression | Ensures files without required format and sender metadata are not silently processed. |
| FILE-04 | Interval count matches interval length (5 min = 288, 15 = 96, 30 = 48 values per day); wrong counts are flagged | High | Unit | regression | Catches incomplete or excessive daily data that could distort totals and analysis. |
| FILE-05 | Duplicate day for the same NMI and register is flagged | Medium | Unit | regression | Prevents duplicate records from being counted twice or producing ambiguous results. |
| FILE-06 | Invalid date format is flagged | Medium | Unit | regression | Prevents records being assigned to the wrong day or failing unpredictably during parsing. |
| FILE-07 | Empty or wrong file type is rejected with a clear message | Medium | UI | regression | Gives users actionable feedback and avoids attempting to parse unusable uploads. |
| DATA-01 | Negative reading is flagged as an exception | High | Unit | regression | Makes potentially invalid or exceptional values visible before they affect calculations. |
| DATA-02 | Quality flags (actual vs estimated) are preserved end to end | High | Unit, UI | regression | Preserves data provenance so users and downstream calculations can distinguish estimates from actual reads. |
| DATA-03 | Missing or null interval value follows the agreed rule | High | Unit | regression | Ensures gaps are handled consistently rather than silently changing totals or completeness. |
| DATA-04 | Daily total equals the sum of its intervals | High | Unit | smoke | Verifies a core calculation used to summarize and validate interval data. |
| DATA-05 | Multi-NMI file keeps results separate per NMI | Medium | Unit | regression | Prevents readings from different customers being mixed in results. |
| DATA-06 | Large file (many days) is processed within a time limit | Medium | API | non-functional | Checks that realistic larger uploads remain responsive and do not exceed the agreed processing limit. |
| UI-01 | Uploading a valid file shows a success summary | High | UI | smoke | Confirms users can complete the main upload workflow and see its outcome. |
| UI-02 | Uploading an invalid file lists errors with record or line references | High | UI | regression | Lets users locate and correct data issues without guessing where they occurred. |
| UI-03 | Estimated and actual reads look different on screen | Medium | UI | regression | Prevents estimates from being mistaken for actual measurements. |
| UI-04 | Interval chart shows the expected number of points | Medium | UI | regression | Checks that the chart represents the full interval series without missing or extra points. |
| UI-05 | Upload page has no serious accessibility violations | Medium | UI (Playwright) | a11y | Catches significant accessibility barriers in the primary upload interface. |
| UI-06 | Upload can be completed using the keyboard only | Low | UI | a11y | Ensures users who cannot use a mouse can still complete the core workflow. |
| CDR-01 | Generic Plans list returns 200 and matches the expected schema | High | API | external | Detects availability or contract changes that could break clients consuming the Plans endpoint. |
| CDR-02 | Pagination is consistent (page, page size, totals, links) | High | API | external | Prevents records being skipped, duplicated, or misreported when clients retrieve multiple pages. |
| CDR-03 | Missing or unsupported version header is handled correctly | Medium | API | external | Verifies version negotiation fails or defaults as specified, avoiding unexpected contract behavior. |
| CDR-04 | Invalid query parameters return a structured error | Medium | API | external | Ensures bad requests receive predictable, useful errors rather than ambiguous or incorrect results. |
| CDR-05 | Plan detail for an unknown plan ID returns the correct error | Medium | API | external | Confirms missing resources are reported consistently so clients can handle them correctly. |