# Concurrent writers

- Assign disjoint files. Give each shared file one owner (main agent or designated writer). Prepare shared files before dependent tasks, including manifests, package skeletons, lint or import-boundary config, dependencies, and lockfiles.
- For interdependent modules, record owners, exports, signatures, and import rules in a file. Create typed stubs for owners to replace only when the interface is missing and parallel development requires it.
- Warn writers that other packages may fail transiently. Have each run and report only its own checks.
- Only when another owner's unfinished test file blocks compilation in a shared Go package, use `go test -overlay` to map the blocking file to empty without editing it. Run final verification without the overlay.
