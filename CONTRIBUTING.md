# Contributing

Thanks for helping build this Cardano tool. Issues and pull requests are welcome.

## Before you open a pull request

- Open an issue first for larger changes, so the approach can be agreed before you spend time on it.
- Keep each pull request focused, explain what changed and why, and add or update tests for behavior changes.
- Run the test suite and make sure it passes:

  ```bash
  node --test tests/smoke.test.mjs
  ```

## Safety rules

- **Never include secrets in issues or pull requests** — no API keys, seed phrases, private keys, passwords, tokens, or real `.env` files. Use placeholders in examples.
- **No mainnet funds or keys in pull requests.** Do not send transactions, embed funded wallets, or require a maintainer to use real funds to review your change.
- **Testnet first.** Anything that talks to a network should be exercised on a Cardano testnet (preprod/preview) or with mock/stubbed data before mainnet is considered, and read-only behavior should stay read-only unless a change is explicitly agreed in an issue.
- Do not fabricate prices, fees, or rewards: if data is simulated, mock, or unavailable, label it that way.

## Security / white-hat disclosure

If you find a security issue, please disclose it responsibly: contact the maintainer privately first (via the GitHub profile [@Kshot3000](https://github.com/Kshot3000)) and give a reasonable window to fix it before publishing details. Do not exploit the issue against real users, funds, or third-party services, and do not include other people's keys or private data in a report.

## License

By contributing, you agree that your contributions are licensed under the Apache License 2.0, the same license as this project (see [LICENSE](LICENSE)).
