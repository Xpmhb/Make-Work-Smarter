# A Unix-style project tree

Here `./` means the current project, `../` its parent, `~/` the user's home, and a leading `/` the filesystem root on Unix. Dot-prefixed files are normally hidden. Use project-relative paths with forward slashes in documentation, including for Windows collaborators. These are project conventions. They require no changes to operating-system directories.

```text
./
├── README.md           Entry point, purpose, owner and how to start
├── docs/               Maintained guidance, decisions and handoffs
├── assets/             Approved reusable media and templates
├── data/
│   ├── raw/            Original inputs, preserved as received
│   └── processed/      Derived data with a reproducible source
├── src/                Maintained implementation
├── bin/                User-facing command entry points
├── scripts/            Maintenance and repeatable transformations
├── config/             Shareable configuration and examples
├── tests/              Checks and fixtures
├── outputs/            Deliverables intended for recipients
├── var/                Project-local changing state or logs
└── tmp/                Disposable scratch work
```

Only create directories with a current use. In a documents-only project, README.md, docs/, assets/ and outputs/ may suffice. Respect a project's existing dist/, build/, or reports/ conventions. Keep machine-local overrides and secret values out of shared configuration. Archive superseded records in an existing archive location with a pointer to the successor.

Example: a signed brief belongs among controlled source documents, an extracted table is derived data, and a client PDF belongs in outputs/. A handoff can point to the brief's acceptance criteria and the exact table revision without copying the whole brief.

For a packet in docs/, a Markdown link to the root README uses ../README.md. For an inventory whose paths start at the project root, say so explicitly.
