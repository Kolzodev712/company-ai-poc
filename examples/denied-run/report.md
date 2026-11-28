# Investigation run_b6910aa6712e43008dda36f1129d3e50

- Status: `failed`
- Failure: `missing_evidence`
- Event: `evt-demo-service-a-001`
- Identity: `investigator`
- Worker mode: `scripted`
- Service mode: `fixture`
- Model: `none`
- Worker adapter: `scripted` (script)
- Service adapter: `fixture` (local_files)
- Policy: `2026.11.25.1`
- Bundle: `company-ai-poc-diagnostics` `1.0.0` `6a4a3ab7eb576a011bfb519ee228a782a5959dd372917c876ada4380119d7454`
- cursor-hub: `14b375bbc77c0dfb15d03cb26f1231c3b5d5d0da`

## Completion checks

- same_run_evidence_references: passed
- required_diagnostics_read: failed

## Authorization decisions

- `dec_8ff3c0bb7dee4afe9dca47d387d86ed7` allowed=false reason=`resource_not_allowed` policy=`2026.11.25.1` operation=`diagnostics.read` resource=`demo-service-b`

## Recorded facts

No evidence was stored.

## Model hypotheses

- No hypothesis is supported without the required evidence.

## Model observations

- No diagnostic document was read.

## Model missing-information list

- The required diagnostic snapshot is missing.

## Evidence ids cited by the model

None.

## Limitations

- Structural validation and resolvable evidence references do not prove that the diagnosis is true. Recorded facts are the diagnostic fields that were stored. Hypotheses are model output and are not facts. A content hash, an S3 ETag, or a fixture filename is not authentication. Configured identities are trusted-runtime labels, not cryptographic workload credentials.
- Service mode is fixture. This run does not prove live service connectivity.
- Worker mode is scripted. This run does not prove model participation.
