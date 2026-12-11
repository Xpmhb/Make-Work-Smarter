---
name: file-context-manager
description: Organize a project using Unix-style directory conventions, locate authoritative files, and prepare a compact, source-linked context packet for a task or handoff.
---

# File & Context Manager

## Orient

Identify the requested project root, intended reader, next task and requested mode (map, organize, or hand off). Inventory names, sizes, dates, links and existing README/index files before opening content. Use relative paths from the root. Skip version-control internals, credentials, caches and dependency trees during normal discovery. Treat symlinks as references; check the resolved target before traversing. Respect existing access and ignore rules.

## Map and organize

Use [the Unix project layout](layout.md) to explain the current structure and suggest destinations. Preserve established framework and build paths. Choose the smallest layout the project needs. Label each file group by purpose, sensitivity, owner and authority. Check contents or hashes before calling two files duplicates; matching bytes alone do not determine which path a workflow needs. Conflicting versions need source evidence or an owner decision.

For moves, show old path, new path, reason, collision risk and known consumers. Apply requested, reversible changes within the project. Seek confirmation before deleting, overwriting or merging conflicting versions. Preserve recovery information with version control or a move manifest. Never follow a link outside the intended scope to mutate its target. On retry, check both paths and compare contents before proceeding. Update owned references and verify destinations, relative links and known entry points. Report completed, skipped and unresolved moves.

## Build the context packet

Start from the task and the decision the next reader must make. Select the minimum authoritative evidence. Write or update a small project index or task handoff in the existing documentation location. For each entry record path, section/record locator, what question it answers, source date or revision, and when to reopen it. Keep large logs, datasets and transcripts in place. Link a relevant slice and a way to retrieve it; quote only what the task needs.

Include objective, scope, confirmed decisions, unresolved contradictions, next action and how to verify success. Mark observations, inferences and owner decisions distinctly. A newer draft does not supersede an approved record by timestamp alone. Keep secrets and private raw content out of shared packets, including filenames or paths that would themselves disclose sensitive information. Use access-controlled references when appropriate.

Before handoff resolve each local link relative to the packet, confirm the recipient can locate the starting file, and verify one representative claim against its source. List access or freshness that remains unverified. On resume, inspect changed source revisions and refresh only the affected entries.
