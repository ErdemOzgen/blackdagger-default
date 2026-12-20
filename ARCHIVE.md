# Default historical inventory

The following 14 legacy Classic files are archived unchanged under `legacy-archive/` for source history. Each file was inspected statically with both the Classic parser (`internal/dag.LoadWithoutEval`, no expansion or execution) and the Portable validator (`blackdagger validate`). No legacy workflow was executed or activated. For v3-compatible offline workflows (including Portable v3 equivalents of benign default workflow patterns), choose one of the [maintained portable examples](README.md).

Summary: **14 of 14** parse cleanly in Classic; **0 of 14** validate in Portable (13 `YAML:document` due to Classic-only fields, 1 `FIELD:name`). Benign patterns now ship as native Portable v3 templates under `portable/`.

| Archived file (`legacy-archive/`) | SHA-256 | Steps | Classic static | Portable static | Compatibility & security decision |
| --- | --- | ---: | --- | --- | --- |
| `default-blackdagger-version.yaml` | `2cfb6b614971ac9fbd02f8e5e05760fe2bf6cf7ecd13700de7467998e310c9ad` | 1 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Classic shell utility; replaced by `management version` and Terminal `system` |
| `default-conditions.yaml` | `8893a2949ae1f28def0f0d6aa996de1c3a76ba1e3738d2fb0e3343c0dfaf8f06` | 4 | Valid (`command`, `params`) | Rejected (`YAML:document`) | Excluded · Classic shell + preconditions; not in Portable 16-action catalog |
| `default-docker-run.yaml` | `e61f6fcccefa00fd67a8082e1532cce77cf2c0492163a10668260c37ece19a25` | 1 | Valid (`docker`) | Rejected (`YAML:document`) | Excluded · Requires Docker daemon and remote URL fetch |
| `default-example-workflow.yaml` | `c5bfcad77194824b6af7d6c02a737b597ccddaeb97db458ce8a10214082f4af7` | 14 | Valid (`command`, scheduled) | Rejected (`YAML:document`) | Excluded · Classic scheduled shell demo; superseded by offline `portable/` templates |
| `default-get-CART-YAMLs.yaml` | `1a2cc9bbdc9e8944aada7c3e1e7e7718927673d70d3ae15dd3e2c0cd8a628d52` | 1 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Remote GitHub pull (`blackdagger pull cart`); offline default prohibits implicit pulls |
| `default-get-DEFAULT-YAMLs.yaml` | `aae4b90e21caf1800cf67af78049d5fa907f0ef0ad254a5bf4340f32120def2d` | 1 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Remote GitHub pull (`blackdagger pull default`); offline default prohibits implicit pulls |
| `default-get-DEVSECOPS-YAMLs.yaml` | `6dc4b7c0cadb4b35e615f0a83869400020a92ca49685af669ef404d2d290daaa` | 1 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Remote GitHub pull (`blackdagger pull devsecops`); offline default prohibits implicit pulls |
| `default-gotty-service.yaml` | `7e75ede8bdf416d4ce073fe1b6bb53cca2d617ac1058dbc13697a4d70b0bc61c` | 1 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Retired high-risk writable GoTTY shell on port 8090; superseded by embedded read-only System Terminal |
| `default-http-request.yaml` | `1e6875b0a0e6b96a6923e89dd979756a3d716dddf9afd3d84c437f1f784f6111` | 1 | Valid (`http`) | Rejected (`YAML:document`) | Excluded · External HTTP executor; outside offline Portable scope |
| `default-jq.yaml` | `9ca81f534b72324043e0e3205bccc61234e9bb875ab10848b93b63760e00c180` | 1 | Valid (`jq`) | Rejected (`YAML:document`) | Excluded · Arbitrary Classic `jq` query and extra fields; superseded by bounded `portable/` examples |
| `default-pass-outout-next-step.yaml` | `2a3460a1943b912d0c58c320960f2054959537786d78235797a4b3b41170e3e9` | 2 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Classic shell variable passing; Portable uses `state.*` and `artifact.*` actions |
| `default-python-script-runner.yaml` | `1d40cff010bf9f80e46d553687fce048641cd3869ac339a04d420a32bac751a5` | 1 | Valid (`command`) | Rejected (`FIELD:name`) | Excluded · Missing top-level `name:` and requires host Python runtime |
| `default-sigint.yaml` | `8a8a6367b62cd38ce8ca54ebfd9b8810bd201df86a567b4eaa4d546c0bbd5645` | 1 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Classic Unix `signalOnStop` shell behavior; non-portable |
| `default-write-file.yaml` | `61cfc975628abab24ef5c6f814278d3f703bcefe96ed44a6d6480daaa81a500e` | 1 | Valid (`command`) | Rejected (`YAML:document`) | Excluded · Arbitrary host filesystem write via shell; Portable uses scoped `artifact.write` |
