# tryLisp

A Common Lisp project using SBCL with Quicklisp and Qlot for dependency management.

## Setup Process

### Phase 1: The Foundation (Global Setup)

| Step | Method | Purpose |
|------|--------|---------|
| Install SBCL | CLI (mise) | Used mise with the `nix:sbcl` provider to get a specific, reproducible Lisp binary |
| Download Quicklisp | CLI (curl) | Fetched the `quicklisp.lisp` installer script |
| Verify Quicklisp | CLI (gpg) | Used GnuPG to ensure the installer was authentic and untampered with |
| Install Quicklisp | REPL (sbcl) | Ran `(quicklisp-quickstart:install)` inside Lisp to set up the global library folder |
| Auto-load Quicklisp | REPL (sbcl) | Ran `(ql:add-to-init-file)` to ensure Quicklisp is ready every time you start Lisp |

### Phase 2: Project Isolation (The "Qlot" Layer)

| Step | Method | Purpose |
|------|--------|---------|
| Install Qlot CLI | CLI (curl) | Installed the standalone `qlot` binary to your home directory |
| Update PATH | CLI (mise.toml) | Added the Qlot bin directory to your mise environment so you can type `qlot` anywhere |
| ASDF Protection | Manual (Editor) | Added the `.qlot` exclusion rules to your `~/.sbclrc` file to prevent version conflicts |
| Initialize Project | CLI (qlot) | Ran `qlot init` in your project folder to create the `qlfile` and `.qlot/` directory |

qlot add <lib|system|pkg>
qlot exec sbcl
