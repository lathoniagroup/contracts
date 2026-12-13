# payouts/

One YAML file per milestone payout, added by pull request:

```yaml
proposal: P-2027-001
milestone: 2
amountEur: 12000
recipient: escrow:P-2027-001        # an escrow id from the contract, never bank details
evidence:
  - evidence/milestones/P-2027-001-2/inspection.pdf
```

Merging starts the Payout workflow. It releases nothing unless accounting and operations approved the
pull request as two different people, and only on testnet until `PAYOUTS_ENABLED` is set on purpose.
