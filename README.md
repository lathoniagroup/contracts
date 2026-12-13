# contracts

Escrow smart contracts and the payout register. Two different approvals per payout.

| | |
|---|---|
| Sector | Capital |
| Kind | contracts |
| Default project type | `smart-contract` |
| Risk tier | critical |
| Physical impact | no |

## Systems in this repository

- `capital.escrow`: Escrow contract
- `capital.payouts`: Payout register

## What every pull request here must pass

- Contract tests (smart-contract)
- Contract static analysis (smart-contract)
- Security review (smart-contract)
- Independent safety review (smart-contract)
- Format and lint (software)
- Tests (software)
- Build (software)
- CodeQL code scanning has no high alerts (software)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/contracts/security/advisories/new), never to an issue.
