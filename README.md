# Membership Inference Attack on a Record Linkage Model

Group project for Macquarie Society of Computing (MQSOC), Session 2, 2026.
Offensive security assessment of privacy leakage in a healthcare-style
privacy-preserving record linkage (PPRL) model.

## Summary
We simulated an adversary who knows the target model's architecture but not
its weights, and tested whether it could infer which patient record pairs
were used in training (membership inference).
- Shadow-model attack, K = 5, 10, 15; four extracted features
- Target AUC ≈ 0.55 (95% CI 0.541–0.557); near chance at low false-positive rates
- Only consistent leak: model confidence (`dist_from_boundary`)
- Overall risk assessed as low for the tested configuration

## My role
Technical lead: designed and implemented the shadow-model,
attack and evaluation pipeline.
Resource Manager: managed deliverables and client submissions.

## Pipeline
1. Make/Train Shadow models: 

## Results
[ROC figure + short table]

## Limitations
...

## Run it
...

## Data note
Sponsor datasets and source code are not included.
