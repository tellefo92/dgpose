# Roadmap

Phase 0 covers documentation only. Implementation phases have not started.
Follow the [working rules](../AGENTS.md), [requirements](requirements.md),
[architecture proposal](architecture.md), and [validation plan](validation.md).

| Phase | Scope | Evidence required before advancing |
| --- | --- | --- |
| 0 | Requirements, design, and working rules | Every requirement has a check. Verify four panel positions, open decisions, and internal links |
| 1 | Measurement methods and acceptance limits | Define independent checks, coverage, tolerances, uncertainty, and explicit reasons to withhold results |
| 2 | Video and timing | Verify R01 decoding and R04 with known timing maps and missing timing information |
| 3 | Camera motion | Verify R05 with controlled and representative camera movement. Document limitations |
| 4 | Player and pose | Verify R01 player selection and R02 wrist tracking through crossings and occlusion |
| 5 | Disc tracking | Verify R02 center and scale estimates with measured coverage around release |
| 6 | Throw classification and events | Verify R02 arm, R03 class, R07 trail window, and R09 release and stop events for each class |
| 7 | Speed | Verify R08 relative wrist speed and R09 and R10 disc speed and uncertainty against independent measurements |
| 8 | Rendering and delivery | Verify R03 and R06 through R11 in rendered output, actual preview behavior, and full regression results |
