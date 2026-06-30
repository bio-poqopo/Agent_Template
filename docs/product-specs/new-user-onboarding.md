# New User Onboarding

## Summary

New users should understand what the system can do, what data is safe to use, and what setup is required before running encrypted healthcare or genetics workflows.

## Target Users

- Biomedical researchers.
- Clinical data science teams.
- Privacy engineering teams.
- Health organization technical administrators.

## User Goals

- Create a project without exposing real sensitive data.
- Understand whether their intended workflow is research, operational, or clinical.
- Learn what inputs are required for encrypted computation.
- Confirm that keys, data custody, and outputs are handled in the right place.

## Core Flow

1. User creates an organization or project.
2. User chooses a workflow category, such as risk scoring, cohort matching, or encrypted analytics.
3. System explains allowed data types and prohibited data uploads.
4. User selects synthetic sample data or registers metadata for an approved dataset.
5. User reviews encryption and key ownership expectations.
6. User runs a sample encrypted computation.
7. System shows encrypted-job lifecycle, decrypted-result boundary, and audit trail.

## Acceptance Criteria

- Users can complete onboarding using synthetic data only.
- The UI clearly marks research-only workflows.
- The user sees where plaintext may exist and where ciphertext is used.
- The onboarding flow does not request raw PHI or real genomic files.
- Audit metadata is created for the sample job.

## Risks

- Users may assume HE makes every part of the workflow private.
- Users may upload sensitive data too early.
- Users may misunderstand approximate HE precision.

## Out Of Scope

- Clinical validation.
- Production compliance attestation.
- Real patient onboarding.

