# Architecture Notes

## App Shape

Fecode should remain desktop-first and use Electron as the application shell.
The renderer should feel like a frontend-native IDE, with plan artifacts, preview, and code
editing all available without leaving the app.

## Recommended Stack

- Electron
- React 19
- Vite
- TanStack Router
- TanStack Query
- Zustand
- Monaco Editor
- xterm.js
- node-pty

## Generated Project Defaults

Generated frontend projects should be lightweight and opinionated by default.

- Tailwind CSS
- class-variance-authority
- tailwind-merge
- lucide-react
- shadcn

Use motion libraries only when the plan calls for them.

## Provider Model

Fecode should support bring-your-own-key providers and local models.

- hosted providers: common mainstream APIs
- local providers: OpenAI-compatible endpoints and models such as Qwen
- one model per project for predictable behavior

## Capability Layer

Provider support should be modeled by capabilities rather than a lowest-common-denominator chat API.

- text generation
- image and screenshot understanding
- structured output
- tool use
- long context
- local endpoint compatibility

## Product Moat

The moat is not generic chat. The moat is the frontend harness.

- frontend-specific planning
- frontend-specific skills
- frontend-specific review loops
- brand-aware design artifacts
- preview-first iteration

## Milestones

1. Desktop shell and project creation flow.
2. Plan Mode with editable artifacts and approval gate.
3. Agent Mode for landing page generation.
4. Internal preview, file browser, and code editor.
5. Review and polish passes for responsive quality and accessibility.
6. Expansion flow for additional pages in the same repo.
