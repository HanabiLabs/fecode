# V1 PRD

## Goal

Ship a desktop application that can take a user brief and produce a frontend-only landing page
with mocked data, using either React/Vite or Next.js depending on the prompt.

## Scope

- desktop-first app shell
- blank-prompt project creation
- Plan Mode with no code generation before approval
- single-model-per-project execution
- landing page generation as the first output
- internal live preview
- code editing inside the IDE
- open preview in the user's browser
- support for screenshots, logos, and reference URLs
- BYOK support for common hosted providers and local models

## Out of Scope for V1

- backend generation
- databases
- auth implementation
- team collaboration
- template marketplace
- multi-model orchestration inside one project

## Plan Mode Output

- brief summary
- target audience
- brand direction
- design system tokens
- typography and spacing rules
- page structure
- section inventory
- reusable components
- copy draft
- motion rules
- responsive rules
- accessibility rules
- implementation checklist
- approval checklist

## Approval Model

- one Approve Plan button
- every plan section remains editable before approval
- no code generation before approval

## Agent Mode Output

- scaffold project locally
- generate landing page UI
- run local preview
- show files and editable code
- support iterative refinement

## IDE Layout

- left rail for projects, skills, provider, and assets
- center conversation area with Plan and Agent modes
- right workspace area for Plan, Preview, Code, Files, and Changes
- bottom area for terminal and dev server logs

## Expansion Path

After the landing page is approved, the user can ask Fecode to extend the same repo with
additional pages and flows.
