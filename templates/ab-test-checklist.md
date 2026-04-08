# A/B Test Launch Checklist

## 1. Hypothesis and Design
- [ ] Hypothesis is specific and falsifiable.
- [ ] Primary metric is defined before launch.
- [ ] Guardrail metrics are defined.
- [ ] Test variants are documented (A vs B).
- [ ] Segmentation and exclusions are defined.

## 2. Instrumentation
- [ ] Events/properties are implemented.
- [ ] Metric definitions are aligned with analytics team.
- [ ] Data quality checks are in place.
- [ ] Exposure event is tracked correctly.

## 3. Statistical Setup
- [ ] Minimum detectable effect (MDE) is defined.
- [ ] Sample size estimate is calculated.
- [ ] Test duration is estimated.
- [ ] Significance and confidence thresholds are fixed.
- [ ] Rules against peeking/p-hacking are documented.

## 4. Release Readiness
- [ ] Feature flag is configured.
- [ ] Rollback plan is prepared.
- [ ] Monitoring dashboards are ready.
- [ ] On-call owner is assigned.

## 5. Execution
- [ ] Launch date and timezone are confirmed.
- [ ] Internal stakeholders are notified.
- [ ] Test starts with expected traffic split.
- [ ] No severe incidents in first 24 hours.

## 6. Decision and Follow-Up
- [ ] Decision criteria are applied as predefined.
- [ ] Results summary is shared with stakeholders.
- [ ] Learnings and next actions are documented.
- [ ] Backlog is updated.
