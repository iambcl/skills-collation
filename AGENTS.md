# Skill routing

Skills live in `engineering_skills/<name>/SKILL.md`, relative to this file. Read the applicable skill before following it. If a skill tool cannot invoke a local skill, read its `SKILL.md` directly and follow its instructions. Resolve supporting files relative to that skill's folder.

## Always apply technical-writing

Read `engineering_skills/technical-writing/SKILL.md` and apply it to every response and written artifact, including explanations, progress updates, documentation, PR descriptions, and commit messages.

## Questions and explanations

Use `engineering_skills/teach/SKILL.md` when the user asks a question or requests an explanation or understanding. Let `teach` compose `how` and `why` as needed for the question.

Trigger by intent, not punctuation. A request such as "can you fix this?" is an action request. Do not trigger `teach` merely because implementing a task requires investigation. A factual question needs only the explanation warranted by its scope.

## Action requests

Use `engineering_skills/show-me-your-work/SKILL.md` whenever the user asks you to perform a task, including small tasks, edits, installations, and other execution requests. Begin the decision trail before substantive work and maintain it through verification and handoff. Follow the skill's log format and review requirements. Record meaningful decisions and checkpoints rather than every tool call.

For a request that combines a question with an action, apply both `teach` to the explanation and `show-me-your-work` to the task. Keep the explanation proportional to what was asked and complete the authorized action.

## New features

When the user asks to build a new feature, component, or capability, read `engineering_skills/brainstorming/SKILL.md` before implementation. Use it to clarify requirements, compare approaches, and produce a design document for approval. Follow its exceptions for fully specified trivial work, explicitly approved throwaway spikes, and a user who opts out of the design discussion.

For this collection, automatic brainstorming applies to new features and explicit design requests. Its upstream description is broader; it does not require a design discussion for routine documentation edits, skill imports, explanations, or maintenance that adds no capability.

Compose the skills by responsibility. `brainstorming` owns the feature design conversation. `show-me-your-work` logs decisions from design through verification. `technical-writing` applies throughout. Use `teach` when the user asks for an explanation, without replacing brainstorming's requirements questions with a teaching session. Brainstorming's goal playback does not require invoking `in-your-own-words` separately.

The upstream handoff references `superpowers:writing-plans`, which is not bundled here. If that skill is available, use it after design approval. Otherwise state that it is unavailable, write an implementation plan from the approved design, and proceed with the authorized work. This fallback does not bypass design approval.

Keep proposed designs in `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` as the skill directs. Read the current `ARCHITECTURE.md` for context, and update it to reflect changes after implementation. Label any proposed architecture separately from the implemented system.

## Architecture reference

Keep a root `ARCHITECTURE.md` as the reference for the project's current architecture. Before changes that affect system structure, read it. If it is missing, create it from the actual implementation before making those changes.

Cover the system overview, component responsibilities and ownership, main runtime and data flows, storage, external dependencies, and key architectural decisions with their reasons. Link to relevant source files. Mark unknown rationale as unknown instead of inventing it.

Update `ARCHITECTURE.md` whenever changes affect components, ownership, interfaces, data flow, dependencies, or architectural decisions. Verify the affected descriptions against the implementation before handing back. Keep it focused on the current system and its design rationale; put task history in the decision trail.

## Other skills

Use `how` and `why` when `teach` needs them or the user explicitly requests them. Use `in-your-own-words` when the user asks for a restatement of their goal. Read each skill from its folder under `engineering_skills`.

These routing rules do not expand the user's task or authorize additional external actions. If a skill requires an unavailable tool, model, or dependency, report the limitation and complete the supported work. Never claim that an unavailable review or check was performed.
