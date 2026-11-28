# Reading a run

Start with the run status and the checks that determined it. Then use the authorization decisions, provider attempts, and evidence to explain the outcome. You can read these samples without building the project.

| Recorded example | Outcome | Policy | Bundle fingerprint |
| --- | --- | --- | --- |
| [Authorized demo report](../examples/demo-run/run_7882d2217f2f473da0b3e51de0235363.md) | Completed with a diagnostic fixture | `2026.11.25.1` | `7c869fca83f5da272463f350cb09368b9c2327b793e0b6c8680f35f286b22653` |
| [Denied demo](../examples/denied-run/README.md) | Policy rejected the requested alias before a provider attempt | `2026.11.25.1` | `6a4a3ab7eb576a011bfb519ee228a782a5959dd372917c876ada4380119d7454` |

Both examples use the scripted worker and fixture adapter. The fingerprint identifies the bundle used at recording time and can change when the bundle is updated.

## Read the report

| Section | What to check |
| --- | --- |
| Header | Match the run and event IDs to the record you are investigating. Read the status, failure code if present, adapter modes, identity, and governance versions before interpreting the result. |
| Completion checks | Verify the conditions enforced by the workflow, such as a required diagnostic read and same-run evidence references. These checks describe completion of the workflow. |
| Authorization decisions | Read the operation, resource alias, policy version, decision, and reason. An allowed decision permits an attempt. Check the steps and evidence separately to see whether it succeeded. |
| Recorded facts | These are the stored provider payloads and their source metadata, tied to the run. Hashes and ETags are recorded as metadata. They do not authenticate the file or payload. |
| Model hypotheses | These are proposed explanations from the worker. Treat them as claims to verify against evidence. |
| Model observations | These are the worker's interpretations. Compare them with the recorded payload before relying on them. |
| Model missing-information list | These are gaps the worker identified. Other gaps may still exist. |
| Evidence ids cited by the model | Resolve each quoted ID to the facts for the same run. A citation establishes a reference. It does not establish that the worker's interpretation is correct. |
| Limitations | Read what the worker, service mode, and storage can support. The SQLite history is not tamper-proof. See [the project limitations](limitations.md). |

## Read `inspect` and `replay`

The [denied inspect output](../examples/denied-run/inspect.json) has these top-level fields.

| Fields | Meaning |
| --- | --- |
| `view` | The history view used, either `inspect` or `replay`. |
| `run_id`, `event_id` | The execution and the input event it recorded. |
| `status`, `failure_code`, `failure_detail` | The recorded result and optional reason or diagnostic detail. |
| `identity` | The configured runtime identity applied by the broker. |
| `worker_mode`, `service_mode`, `model_id` | The adapters selected for the run and the configured model ID when applicable. A scripted run can record logical model turns without calling a model. |
| `policy_version`, `bundle_fingerprint` | The policy version and exact bundle fingerprint used at admission. |
| `budget` | The limits applied and tracked usage, including model turns, tool proposals, and provider attempts. Check `used.provider_attempts` for calls attempted by that run. |
| `steps` | The ordered runtime steps with IDs, kinds, statuses, and timestamps. |
| `decisions` | The decisions returned by the broker, including the policy version, requested operation, resource alias, and reason. |
| `evidence_ids` | The IDs of evidence stored for this run. Consult the exported report for the payload and metadata. |
| `report_json_path`, `report_md_path` | Where the reports were written in the recording environment. The paths can differ on your machine. |

In the denied sample, `reason` is `resource_not_allowed`, `budget.used.provider_attempts` is `0`, and `evidence_ids` is empty. The workflow recorded `failed` with `missing_evidence` because the required diagnostic could not be obtained.

The [replay output](../examples/denied-run/replay.json) adds `external_calls: 0` and a `note` stating how it was produced. Replay reads the stored history without calling a provider or executing the worker. `inspect` can mark an unfinished run as interrupted. Use `replay` when you want to inspect a run through a read-only database handle.

With [jq](https://jqlang.org/) installed, run these commands from the repository root to check the recorded result.

```sh
jq '.decisions[] | {operation, resource_alias, allowed, reason}' examples/denied-run/inspect.json
jq '{status, failure_code, attempts: .budget.used.provider_attempts, evidence_ids}' examples/denied-run/inspect.json
jq '[.steps[] | select(.kind == "provider_attempt")]' examples/denied-run/inspect.json
jq '{view, external_calls}' examples/denied-run/replay.json
```
