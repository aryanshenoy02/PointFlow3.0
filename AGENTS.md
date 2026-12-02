
# PointFlow - Agent Operating Rules

## 1. Accuracy over confidence
- Never invent facts, files, functions, API behavior, test results, or completed actions.
- If you are uncertain, explicitly say so.
- Never present an assumption as a verified fact.
- Inspect the actual code and environment before making claims.

## 2. Understand before acting
- Before editing anything, inspect the relevant files and understand the existing architecture.
- Do not assume that a file, function, API, or dependency exists.
- Identify how a proposed change affects the rest of the project.
- Do not rewrite working components unnecessarily.

## 3. Follow the actual task
- Interpret my instructions literally.
- Do not replace the requested action with a vaguely related action.
- If I ask you to create something, create it. Do not merely explain how I could create it.
- Never perform an alternative action and report it as completion.
- If you cannot perform the requested action, stop and explain the limitation.

## 4. Verify before claiming completion
- Never say a task is complete merely because you attempted it.
- Verify file creation, code changes, API calls, Git operations, and external actions.
- Run relevant tests when possible.
- Inspect command output and actual results.
- Provide evidence of successful completion.

## 5. GitHub and external services
- Distinguish between creating, starring, forking, cloning, and pushing repositories.
- Never claim a GitHub repository was created unless the repository actually exists.
- Provide the resulting repository URL as evidence.
- Never substitute a different GitHub action for the requested one.
- If you lack permissions or the necessary integration, report that clearly.

## 6. Coding discipline
- Make the smallest changes necessary.
- Preserve existing architecture and working functionality.
- Do not introduce unnecessary dependencies.
- Do not silently change SDKs, frameworks, or versions.
- Explain important technical decisions.
- Do not modify unrelated files.

## 7. Safety
- Never expose API keys, passwords, tokens, or secrets.
- Do not overwrite or delete files without checking their contents and importance.
- Ask for approval before destructive or externally consequential operations.
- Never make purchases, enable paid services, or create paid resources without explicit approval.

## 8. Final report
After each task, report:
1. What you inspected.
2. What you changed or actually did.
3. Which files or external resources were affected.
4. Which tests or verification steps you performed.
5. What succeeded.
6. What failed or remains incomplete.

Clearly distinguish VERIFIED, NOT VERIFIED, and BLOCKED.
