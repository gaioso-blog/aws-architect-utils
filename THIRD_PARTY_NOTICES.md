# Third-Party Notices

This Power includes material adapted from the open-source projects below. The rest of the repository is distributed under the [MIT License](LICENSE).

## AWS Architecture Diagram Skill

- **Source:** <https://github.com/vidanov/aws-architecture-diagram-skill>
- **Used in:** `skills/aws-architecture-diagram/SKILL.md` and `skills/aws-architecture-diagram/references/`
- **Based on:** v1.1.0, synced with commit `d54bf54` (2026-10-04)
- **Changes:** Comic Sans MS on all text, AWS 2026 icons, retired-icons list, storage color `#7AA116`, and frontmatter for this Power
- **License:** MIT

```
MIT License

Copyright (c) 2026 Alexey Vidanov

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Well-Architected Skills & Steering for AI Coding Agents

- **Source:** <https://github.com/aws-samples/sample-well-architected-skills-and-steering>
- **Used in:** `wa-review`, `security-assessment`, `reliability-improvement-plan`, `cost-optimization-audit`, `performance-efficiency`, `sustainability-optimization`, `architecture-decision-record`, `migration-readiness`
- **Based on:** the first published versions of those skills (May 2026). They have since been rewritten and extended in this repository.
- **License:** MIT No Attribution (MIT-0), Copyright Amazon.com, Inc. or its affiliates. No attribution is required; it is listed here to record provenance.
- **Status:** the source repository is deprecated. Its successor is the `aws-well-architected-review` skill in [Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws).

## MCP servers (external dependencies, not bundled)

`mcp.json` launches these servers at runtime with `npx` and `uvx`. Their code is not included in this repository and is governed by its own license.

| Server | Package | Source | License |
|---|---|---|---|
| `aws-pricing-calculator` | `sample-aws-pricing-calculator-mcp` (npm) | <https://github.com/aws-samples/sample-aws-pricing-calculator-mcp> | MIT-0 |
| `aws-pricing-api` | `awslabs.aws-pricing-mcp-server` (PyPI) | <https://github.com/awslabs/mcp/tree/main/src/aws-pricing-mcp-server> | Apache-2.0 |
