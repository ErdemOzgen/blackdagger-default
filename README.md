<p align="center">
  <img src="./assets/images/blackdagger.png" width="140" alt="BlackDagger">
</p>

<h1 align="center">BlackDagger · Default Workflows</h1>

<p align="center">
  Ten verified, offline-ready workflow templates bundled directly into <strong>BlackDagger v3</strong> (<code>3.0.0-local</code>), plus 14 archived legacy Classic YAML definitions under <code>legacy-archive/</code>.
</p>

---

## Included Templates ([portable/index.json](portable/index.json))

| Template | Engine | What it demonstrates |
| --- | --- | --- |
| [Daily volume](portable/daily-volume.yaml) | Cross-edition (`jq`) | Count daily batches and total processed records. |
| [Response times](portable/response-times.yaml) | Cross-edition (`jq`) | Measure sample count plus fastest and slowest latency in milliseconds. |
| [Unique visits](portable/unique-visitors.yaml) | Cross-edition (`jq`) | Compare total visits against distinct visitor IDs. |
| [Config validation](portable/config-validation.yaml) | Portable actions | Pick, normalize, render, and archive an offline configuration check. |
| [Change approval](portable/change-approval.yaml) | Portable actions | Stage a change plan, emit a custom wrapper note, pause at a human approval gate, and write a ticket artifact. |
| [Conditional routing](portable/conditional-routing.yaml) | Portable actions | Pick a route flag, evaluate branch inputs, store active branch state, and emit the selected path. |
| [Step state handoff](portable/step-state-handoff.yaml) | Portable actions | Pass structured values across workflow steps using `state.set`/`state.get`, render output, and clean up state. |
| [Scoped artifact write](portable/scoped-artifact-write.yaml) | Portable actions | Write, list, and read back a scoped local artifact safely inside the workspace. |
| [JSON pipeline transform](portable/json-pipeline-transform.yaml) | Portable actions | Aggregate numeric metrics, extract metadata, normalize JSON, and render a concise summary. |
| [Multi-stage pipeline](portable/multi-stage-pipeline.yaml) | Portable actions | Exercise checkpoints, custom wrapper actions, human release sign-off, and artifact archiving. |

## Try Any Template in Seconds

1. Start BlackDagger with `./bin/blackdagger start-all`.
2. Open **Library → Default**, pick any template, and click **Use template**.
3. Validate the graph in **Editor**, click **Start**, and compare **Masked output** against the [documented expected results](../../blackdagger/docs/source/components/workflow-collections.rst).

Every copied workflow receives its own stable ID and 20-revision version history, independent of future library updates.

## Maintaining This Collection

Keep each template's ID, filename, `portable/index.json`, and SHA-256 digest in sync, then verify all 30 workspace templates from the shared parent directory:

```sh
python3 -B blackdagger/acceptance/library.py
```

Read the [workflow authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before adding or modifying templates.

## Legacy Archive ([ARCHIVE.md](ARCHIVE.md))

All **14 historical Classic YAML files** are archived untouched under `legacy-archive/` with SHA-256 digests and static compatibility checks (`14/14` Classic static parse valid, `0/14` Portable valid). Benign workflow patterns are superseded by the native Portable v3 templates above.
