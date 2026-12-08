# Contributing to Analogous Design Lab Open Source

Thank you for helping improve open color science, optical contrast metrology, and accessible design tooling.

## How to Contribute

1. **Report Contrast or Gamut Edge Cases**: Use the *Audit Verification* issue template if an APCA $L_c$, WCAG 2.1 ratio, or OKLCH gamut clamp produces unexpected math on an edge color pair.
2. **Propose Studio Enhancements**: Open a structured *Feature Request* specifying the affected studio route (`/generate`, `/visualizer`, `/cutout-studio`, `/daily-palette`, etc.), workflow goal, and expected output format.
3. **Pull Requests (Open-Core Packages)**:
   - Write pure, zero-dependency TypeScript with strict type safety.
   - Include deterministic unit tests using Node's native `node:test` runner (`npm test`).
   - Follow our zero-emoji UI policy (SVG iconography or typographic entities only).
   - Verify color pairs satisfy perceptual APCA-W3 thresholds ($|L_c| \ge 75$ body text, $|L_c| \ge 60$ controls/UI).

## Code of Conduct

Be constructive, data-driven, and respectful in all engineering discussions.
