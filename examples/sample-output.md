# HubSpot Marketing Tier Billing Audit (DRY_RUN)

- **Billing Cutoff Reference:** 2026-11-30T00:00:00.000Z
- **Tier Limit:** 10000 | **Safety Buffer:** 5% | **Target Cap:** 9500
- **Observed Marketable Contacts:** 9640 (Estimated Overage Above Target Cap: 140)
- **Eligible Non-Marketing Candidates:** 3 (Skipped Protected Domain: 1)
- **Dry Run Mode:** true
- **Projected Marketable Count After Run:** 9640

## Candidate Breakdown
- `YOUR_SAMPLE_CONTACT_ID_1` (`zzz_test_bounced_001@example.invalid`) -> `hs_marketable_status=false` [HARD_BOUNCE]
- `YOUR_SAMPLE_CONTACT_ID_2` (`zzz_test_unqualified_002@example.invalid`) -> `hs_marketable_status=false` [DISQUALIFIED_STATUS:UNQUALIFIED]
- `YOUR_SAMPLE_CONTACT_ID_3` (`zzz_test_stale_003@example.invalid`) -> `hs_marketable_status=false` [UNENGAGED_OVER_180D]