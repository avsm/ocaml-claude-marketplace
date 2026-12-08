# OCaml Claude Marketplace

Plugins for OCaml development in Claude Code, Codex, and Grok Build,
based initially on the experiences in
<https://anil.recoil.org/notes/2025-aoah>

## Installation

### Claude Code

```
/plugin marketplace add avsm/ocaml-claude-marketplace
```

Then install the OCaml development plugin:

```
/plugin install ocaml-dev@ocaml-claude-marketplace
```

### Codex

```
codex plugin marketplace add avsm/ocaml-claude-marketplace
codex plugin add ocaml-dev@ocaml-claude-marketplace
```

### Grok Build

The Grok Build terminal already accepts the Claude marketplace files.

```
grok plugin marketplace add avsm/ocaml-claude-marketplace
grok plugin install ocaml-dev --trust
```

Grok Build also loads this repository as a marketplace from
`.cursor-plugin/marketplace.json`. Install `ocaml-dev` from that
marketplace.

Skills and commands are the files under `plugins/ocaml-dev`. `.lsp.json`
is the LSP configuration for Claude Code and Grok Build.

## Available Plugins

### ocaml-dev

Comprehensive OCaml development toolkit including:

**Slash Commands:**
- `/init-ocaml [project-name]` - Initialize a new OCaml project with dune, opam, CI, and standard files
- `/port-to-dune` - Migrate ocamlbuild/topkg projects to dune
- `/add-rfc <rfc-number>` - Fetch an IETF RFC and integrate with ocamldoc citations
- `/ocaml-npm` - Set up npm publishing for js_of_ocaml/wasm_of_ocaml projects
- `/tidy [file-or-directory]` - Refactor OCaml code to be more idiomatic

Each skill below is also a slash command, under the skill's name.

**Skills (auto-invoked):**

*Project & Build:*
- **project-setup** - Project structure, metadata, and CI
- **dune-migration** - Migration from ocamlbuild/topkg (`_tags`, `.mllib`, `pkg.ml`)
- **npm-publishing** - npm packages via js_of_ocaml and wasm_of_ocaml
- **rfc-integration** - IETF RFCs and ocamldoc citations

*Code Quality:*
- **ocaml** - Interfaces, `result`, dune, and the libraries this plugin assumes
- **code-style** - Refactoring patterns, names, and module hygiene
- **doc-style** - Comments and ocamldoc in the voice of a POSIX manual page
- **ocaml-docs** - odoc warnings, reference syntax, and cross-package references
- **review-ocaml** - Interface review, then one pass per module
- **result** - `Result` values and `let*` bindings
- **tutorials** - `.mld` tutorials with MDX examples

*OCaml 5 & Concurrency:*
- **eio** - Eio concurrency patterns, switches, fibers, mocks
- **effects** - Algebraic effects design (effects vs exceptions, layered design)

*Library-Specific:*
- **cmdliner** - CLI design following Daniel Bünzli's principles
- **jsont** - Type-safe JSON encoding/decoding with jsont
- **logs** - Per-module log sources and levels with the Logs library
- **progress** - Terminal progress bars and spinners

*Testing & Profiling:*
- **testing** - Alcotest, Eio mocks, and test layout
- **fuzz** - Fuzz testing with Crowbar (roundtrips, crash-safety, boundaries)
- **memtrace** - Allocation profiling and hotspot analysis
- **security** - Checks for parsers, integers, buffers, and cryptographic use

*OxCaml Extensions:*
- **oxcaml** - Modes, stack allocation, unboxed types, SIMD, zero-alloc annotations

**LSP Integration:**
- ocamllsp for `.ml`, `.mli`, `.mly`, `.mll` files

## User Configuration

Create `~/.claude/ocaml-config.json` for personalized settings:

```json
{
  "author": {
    "name": "Your Name",
    "email": "you@example.com"
  },
  "license": "ISC",
  "ci_platform": "github",
  "git_hosting": {
    "type": "github",
    "org": "your-username"
  },
  "ocaml_version": "5.2.0"
}
```

If not configured, commands will prompt for required values.

## CI Platform Support

The plugin includes CI templates for:
- GitHub Actions
- Tangled.org
- GitLab CI

Select your preferred platform in the configuration.

## License

ISC License
