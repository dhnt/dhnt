# Packages and the `dhnt` CLI

The Go reference implementation, module `github.com/dhnt/dhnt`. Moved here
from the README; the text is unchanged.

## Packages

### `github.com/dhnt/dhnt` — language primitives

```go
import "github.com/dhnt/dhnt"

// Apply the vowel-insertion rule.
out, _ := dhnt.EncodeWord("hello")          // "helilo"
out, _  = dhnt.EncodePhrase("how are you")  // "howu are you"

// Validate a candidate dhnt word.
ok := dhnt.IsCanonical("basohe")            // true

// Round-trip non-negative integers.
enc := dhnt.EncodeDecimal(2018)             // "jubajiahe"
n, _ := dhnt.DecodeDecimal(enc)             // 2018
```

### `github.com/dhnt/dhnt/catalog` — curated SDLC skill catalog

A community-shared, lifecycle-organised catalog of LLM-instruction
skills any agent harness can adopt. Embedded in the binary via
`//go:embed`; consumers pay zero filesystem cost.

```go
import "github.com/dhnt/dhnt/catalog"

for _, s := range catalog.ByPhase("review") {
    fmt.Println(s.Name, "—", s.Description)
}

if s, ok := catalog.Lookup("commit"); ok {
    // s.Body is the markdown instruction the LLM should follow.
    // s.Executor is one of: markdown, builtin, cnl.
    runSkill(s)
}
```

Skills are organised by SDLC phase: discover, plan, build, test,
review, commit, integrate, release, deploy, operate, maintain,
document, onboard. Each entry has YAML frontmatter (name,
description, phase, executor, aliases) plus a markdown body the
LLM follows.

The `executor:` field signals dispatch:

- `markdown` (default): hand the body to the LLM as instructions.
- `builtin`: consumer dispatches to a Go executor it registered
  under the same name (e.g. ycode's `internal/runtime/builtin/`).
- `cnl`: dispatch via the typed-AST machinery in
  `github.com/dhnt/dhnt/skills`. Reserved for the future
  programmatic-skill layer.

`v0.2.0-alpha.3` ships **42 skills across all 13 lifecycle
phases** — discover (3), plan (4), build (5), test (4),
review (3), commit (3), integrate (4), release (3),
deploy (2), operate (4), maintain (2), document (3),
onboard (2). The catalog covers the full software-development
lifecycle from greenfield exploration through to production
operation and maintenance. Future alphas refine and extend
this set rather than fill new phases.

### `github.com/dhnt/dhnt/skills` — multilingual skill CNL

A four-layer pipeline for authoring deterministic skill specifications
that can be written and read in any natural language.

This is the existing Skill-CNL format and its serialization grammar. It remains
supported independently of Bash# executable syntax. "Skill" here means a
specification (Skill-CNL) or a markdown instruction (the catalog above); the
executable form is a [Bash#](https://github.com/bashsharp/bashsharp) file,
where one file is both script and skill. Skill-CNL is not a second
executable syntax. Its closed multilingual
glossary binds application-specific meanings; it does not enumerate all words
allowed by dhnt's word-formation rules.

```
[Layer 0]  free prose in any natural language    (author-facing)
   ↓ LLM normaliser  (separable; not in this drop)
[Layer 1]  glossary-locked CNL in source language
   ↓ deterministic glossary lookup + dhnt encode
[Layer 1.5]  dhnt canonical form  (a-z + spaces only)
   ↓ regular parse
[Layer 2]  typed AST keyed by dhnt identifiers
   ↓ interpret + dispatch  (separable)
[Layer 3]  Wasm leaves + AST orchestrator
```

Validity is defined by transpilability: a skill is valid iff it
transpiles cleanly into Layer 1.5. The dhnt encoder *is* the
validator. Layer 1.5 is purely machine-facing — humans never have to
read it; if they want to, they can run the transpiler to check.

```go
import "github.com/dhnt/dhnt/skills"

// The package ships an embedded seed glossary covering the structural
// keywords and a handful of generic primitives. Layer your own
// domain glossary on top with Glossary.Merge.
g, _ := skills.SeedGlossary()

s := skills.Skill{
    Name: "salutoyu",
    Caps: []string{"core"},
    Steps: []skills.Step{{
        Name:      "feritisitu",
        Primitive: "porinito",
        Args:      []skills.Arg{{Name: "value", Value: skills.NewRef("texuto")}},
    }},
}

dh,  _ := skills.LineariseDhnt(s)              // a-z + spaces only
ast, _ := skills.ParseDhnt(dh)                  // back to AST
en,  _ := skills.LineariseLang(s, g, "en")     // human-readable English
zh,  _ := skills.LineariseLang(s, g, "zh")     // human-readable Chinese
```

`examples/release_pipeline` shows the full multi-language roundtrip.

## Quick start

```sh
go get github.com/dhnt/dhnt@latest

go run github.com/dhnt/dhnt/examples/encoder_basic
go run github.com/dhnt/dhnt/examples/release_pipeline
```

Or clone and run the test suite:

```sh
git clone https://github.com/dhnt/dhnt
cd dhnt
go test -race ./...
```

## Installing the `dhnt` CLI

The `dhnt` command is the runtime for dhnt-lang skills — most notably
`dhnt conductor`, the goal-oriented orchestrator. The CLI lives in
[`cmd/dhnt`](../cmd/dhnt) (module path `github.com/dhnt/dhnt`).

There are no prebuilt binaries yet (CI builds and tests only — see
[`.github/workflows/ci.yml`](../.github/workflows/ci.yml)), so install
from source with the Go toolchain (Go 1.x):

```sh
# 1. Install directly with the Go toolchain (puts `dhnt` in $(go env GOBIN),
#    which defaults to $(go env GOPATH)/bin — make sure it is on your PATH):
go install github.com/dhnt/dhnt/cmd/dhnt@latest

# 2. …or build from a clone:
git clone https://github.com/dhnt/dhnt
cd dhnt
go build -o dhnt ./cmd/dhnt
#    then move it onto your PATH, e.g.:
mv dhnt "$(go env GOPATH)/bin/"   # or: sudo mv dhnt /usr/local/bin/
```

Verify the install:

```sh
dhnt --help
```

Once `dhnt` is on your PATH, skills such as `dhnt conductor . --goal
"…" --verify "…"` are runnable; without it, the conductor skill can
only be followed by hand (e.g. via `bashy weave`).

