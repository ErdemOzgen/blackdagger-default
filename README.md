<p align="center">
  <img src="./assets/images/blackdagger.png" width="140" alt="BlackDagger">
</p>

<h1 align="center">BlackDagger · Default Workflows</h1>

<p align="center">
  Five verified, offline-ready workflow templates bundled directly into <strong>BlackDagger v3</strong> (<code>3.0.0-local</code>), plus a tamper-evident audit archive of 14 legacy YAML definitions.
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

## Try Any Template in Seconds

1. Start BlackDagger with `./bin/blackdagger start-all`.
2. Open **Library**, pick a template, and click **Use template**.
3. Validate the graph in **Editor**, click **Start**, and compare **Masked output** against the [documented expected results](../../blackdagger/docs/source/components/workflow-collections.rst).

Every copied workflow gets its own stable ID and 20-revision version history, independent of future library updates.

## Maintaining This Collection

Keep each template's ID, filename, `portable/index.json`, and SHA-256 digest in sync, then verify all 15 workspace templates from the shared parent directory:

```sh
python3 -B blackdagger/acceptance/library.py
```

Read the [workflow authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before adding or modifying templates.

## Legacy Archive ([ARCHIVE.md](ARCHIVE.md))

All **14 historical top-level YAML files** remain untouched and excluded from Portable execution. Each file is indexed with its SHA-256 digest and static compatibility check (`14/14` Classic static parse valid, `0/14` Portable valid).
