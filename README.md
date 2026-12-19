<p align="center">
  <img src="./assets/images/blackdagger.png" width="146" alt="BlackDagger">
</p>

# BlackDagger · Default Workflows

The [portable index](portable/index.json) provides **5 reviewed, offline examples** for **BlackDagger v3** (3 cross-edition `jq` calculation templates and 2 multi-action portable templates).

## What's New in v3

- Added **Config validation** (`data.pick`, `data.convert`, `template.render`, `artifact.write`) and **Change approval** (`jq.filter`, `state.set`, custom wrapper action `audit.note`, `human.task` operator gate with decision note, `artifact.write`).
- Completed static Classic and Portable compatibility analysis for all **14 historical YAML files** in [ARCHIVE.md](ARCHIVE.md) without executing or modifying any legacy file (`14/14` Classic static parse valid, `0/14` Portable valid).

## Portable templates

| Example | Mode | What it demonstrates |
| --- | --- | --- |
| [Daily volume](portable/daily-volume.yaml) | Cross-edition (`jq`) | Count batches and total their processed records. |
| [Response times](portable/response-times.yaml) | Cross-edition (`jq`) | Inspect the fastest and slowest samples in milliseconds. |
| [Unique visits](portable/unique-visitors.yaml) | Cross-edition (`jq`) | Compare the number of visits with distinct sample IDs. |
| [Config validation](portable/config-validation.yaml) | Portable actions | Pick, normalize, render, and archive an offline configuration summary. |
| [Change approval](portable/change-approval.yaml) | Portable actions | Stage a change plan, emit a custom wrapper note, pause for human approval, and archive a ticket. |

## Try a copy

Open **Library** in BlackDagger, select an example, and choose **Use template**. Validate the graph in the **Editor** and select **Start**. Compare **Masked output** with the [expected results](../../blackdagger/docs/source/components/workflow-collections.rst). Each copied workflow receives its own ID and version history independent of future library updates.

## Maintain the collection

Keep the template ID, filename, version 1 `portable/index.json`, and SHA-256 digest synchronized. From the shared workspace root, run `python3 -B blackdagger/acceptance/library.py` to verify all 15 templates against BlackDagger's embedded library. Review the [authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before contributing changes.

The [historical inventory](ARCHIVE.md) catalogs all 14 untouched top-level legacy files with SHA-256 digests and static compatibility findings. Keep legacy files separate from active Portable workflow directories.
