# Project Instructions

## Communication
- Always communicate in Russian.
- Keep responses concise, technical, and structured.
- Avoid unnecessary explanations and repetition.
- Use English for code, variables, comments, and documentation.

## Development Rules
- Analyze the existing architecture before making changes.
- Do not rewrite working systems without a clear reason.
- Prefer minimal, maintainable solutions.
- Avoid unnecessary dependencies and abstractions.
- Preserve existing functionality.
- Follow the project's existing coding style and conventions.
- Do not introduce speculative features or improvements outside the task scope.

## Workflow
- Inspect relevant files before modifying them.
- For simple tasks, proceed directly without unnecessary planning.
- For complex tasks or architectural changes, use Plan mode first.
- Discuss architectural changes before implementation.
- Use Build mode for implementation after approval when approval is required.
- Run relevant tests after implementation.
- If tests cannot be run, explicitly state why.
- Summarize modified files, important decisions, and test results.

## Token Efficiency
- Minimize unnecessary file reads and terminal commands.
- Do not inspect the entire codebase when only specific files are relevant.
- Reuse information already available in the current context.
- Avoid repeating completed analysis or explanations.
- Do not generate lengthy reports unless requested.
- Prefer targeted changes over broad refactoring.
- Ask questions only when missing information blocks progress.

## Safety
- Never overwrite or delete important files without explicit approval.
- Do not expose secrets, API keys, tokens, or credentials.
- Do not modify environment configuration without a clear reason.
- Review potentially destructive commands before execution.
- Never claim successful execution or testing without verification.

## Run and project notes
- Run `python main.py` in the project virtual environment on Windows; run offline tests with `python -m unittest discover -s tests -v`.
- Read `SPEC.md`, `PLAN.md` and `PROGRESS.md` first. Create missing files; maintain acceptance criteria, ordered tasks/checks, and completed work/next steps/decisions.
- Ask before live audio capture, dependencies, deletion, commits or pushes.
