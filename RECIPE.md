# Recipe — add a `guide` command to a CLI

This is the how-to companion to [PROTOCOL.md](PROTOCOL.md). It's the exact pattern
the [reference implementations](README.md#reference-implementations) follow. Four
edits; ~20 minutes; language-neutral.

If your tool is a **pure CLI with no server**, skip step 3 (the HTTP endpoints).

---

## Step 1 — write the guide content

The guide is a structured object (the JSON agent-skill flavor, RECOMMENDED) or a
markdown string (the markdown flavor). Write it as a function that returns the
data, so it is embedded at build time — never fetched.

In **Go** (JSON agent-skill flavor):

```go
// guide.go — no build tag; available in every binary distribution.
package main

import "fmt"

func guideData() map[string]interface{} {
	return map[string]interface{}{
		"myapp":    "a one-line description of what the tool is",
		"one_liner": "the elevator pitch — what it does and how, in 1-3 sentences",
		"model": map[string]string{
			"split":   "how the architecture divides (e.g. fat client / thin server)",
			"storage": "where state lives",
		},
		"loop": []string{
			"myapp init        # first-time setup",
			"myapp run         # the main action",
			"myapp next        # the next best step",
		},
		"concepts": map[string]interface{}{
			"icp":   "what an ICP is in this tool",
			"brief": "what a brief is",
		},
		"commands": map[string]interface{}{
			"local":  []string{"myapp run", "myapp status"},
			"cloud":  []string{"myapp-cloud start --panel ..."},
		},
		"examples": []map[string]interface{}{
			{"goal": "do the main thing", "do": []string{"myapp run", "myapp next"}},
		},
		"gotchas": []string{
			"stdout is JSON by default; use --human for readable text",
			"this flag is confusing because ...",
		},
		"version":  Version,
		"see_also": []string{"myapp help-json", "myapp version"},
	}
}

// guideHuman returns a readable markdown rendering for --human mode.
func guideHuman() string {
	return "# myapp guide — the complete agent skill\n\n...markdown...\n"
}

// cmdGuide is the `myapp guide` entrypoint. JSON by default; --human for markdown.
func cmdGuide() {
	out.Emit(map[string]interface{}{
		"result": "success", "version": OutputVersion, "guide": guideData(),
	}, func() { fmt.Print(guideHuman()) })
}
```

In **machin** (markdown flavor, like chatsnip):

```
func guide_text(base) (t) {
    t = "# myapp guide — the complete operator reference\n" +
        "\n## Quickstart\n  myapp run\n  myapp next\n..."
}

func cmd_guide() {
    base := env("MYAPP_API")
    if base == "" { base = "https://myapp.example.com" }
    println(guide_text(base))
}
```

## Step 2 — wire the CLI command

Add `guide` to your command dispatch, and advertise it in `help` / `help-json`.

In **Go**:

```go
// main.go
r.Add("guide", func(args []string) { cmdGuide() })

// help text
//   guide                                 Print the embedded agent skill (model, loop, examples)
```

In **machin**:

```
} else if cmd == "guide" {
    cmd_guide()
}
```

## Step 3 — serve `/guide` and `/llms.txt` (only if your tool runs an HTTP server)

In **Go** (local-build-only file, since the cloud worker has no server):

```go
//go:build local

package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"os"
)

func llmsTxt() string {
	port := "http://localhost:8090"
	if p, err := os.ReadFile(portFile); err == nil && len(p) > 0 {
		port = "http://localhost:" + string(p)
	}
	return "# myapp — what it is, operated by AI agents\n\n" +
		"FIRST: read " + port + "/guide (or run: myapp guide) — the complete agent skill.\n" +
		"Quick start:\n  myapp run\n  myapp status\n"
}

func guideHTTPHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"result": "success", "version": OutputVersion, "guide": guideData(),
	})
}

func llmsTxtHTTPHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "text/plain; charset=utf-8")
	fmt.Fprint(w, llmsTxt())
}
```

Route them:

```go
mux.HandleFunc("/guide", guideHTTPHandler)
mux.HandleFunc("/llms.txt", llmsTxtHTTPHandler)
```

## Step 4 — document + bump

- Add a short **Guide** section to your README naming the command and the HTTP
  endpoints (if any). (Copy one from a reference tool.)
- Add `guide` to your command catalog / `help-json` so the docs-sync tests (if
  any) stay aligned.
- Bump your version.

## Verify

```sh
# CLI: JSON by default
myapp guide | jq '.guide.one_liner'        # -> the elevator pitch

# CLI: human markdown
myapp guide --human | head                 # -> "# myapp guide — ..."

# HTTP (if the tool runs a server)
curl -s http://localhost:PORT/guide | jq '.guide.loop'
curl -s http://localhost:PORT/llms.txt     # -> the short breadcrumb

# discovery: help should advertise guide
myapp help | grep guide                    # -> guide  Print the embedded agent skill
```

## Gotchas seen in the field

- **Embed, don't fetch.** The guide MUST be in the binary. A runtime URL fetch
  defeats the purpose (offline machines, air-gapped workers, customers who never
  see your docs site). Use `//go:embed` or an in-source constant.
- **Split build-tagged HTTP handlers.** If you ship two binaries (full + cloud)
  and only the full one runs a server, put the HTTP handlers in a
  `//go:build local` file and the `guideData()`/`cmdGuide()` in a no-tag file so
  both binaries get the CLI command.
- **Keep the docs-sync tests happy.** If you have a `CommandCatalog` ↔
  `help-json` ↔ README table invariant (like automaintainer does), add `guide`
  to all three in the same commit or the tests fail.
- **`guide` is not `help`.** Don't duplicate the command catalog in the guide;
  point at `help-json` from `see_also` instead. The guide is the model and the
  loop; `help` is the flag list.
