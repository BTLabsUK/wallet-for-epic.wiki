Bug reports, translations and code are all welcome.

## Where things go

- **Source, issues and merge requests:** GitLab,
  [gitlab.com/epic-cash-bt/wallet-for-epic](https://gitlab.com/epic-cash-bt/wallet-for-epic).
  GitHub, [BTLabsUK/wallet-for-epic](https://github.com/BTLabsUK/wallet-for-epic), is an exact
  read-only copy.
- **Wallet engine changes** (slates, keys, transactions, Epicbox, the node client) belong in
  [LEPIC](https://gitlab.com/epic-cash-bt/lepic); binding changes in
  [lepic-flutter](https://gitlab.com/epic-cash-bt/lepic-flutter).
- **Security problems** go to **support@btlabs.uk**, never to a public issue.

## Making a change

1. [Build the app](Building-from-source).
2. For anything larger than a small fix, open an issue first so we can agree on the approach.
3. Keep each commit to one logical change.
4. Before you open a merge request, run `flutter analyze` and `flutter test` in `app/`, or
   `tools/check.sh` from the repository root.
5. User-facing text goes through the ARB files in `app/lib/l10n/` (English in `app_en.arb`); run
   `flutter gen-l10n` after editing them. Other languages may stay untranslated in your change.
6. Tests that need the network stay opt-in: never add a test that reaches a real node, relay or
   Tor to the default run.

## Commit messages

One or two plain sentences that say what changed and why, in the present tense, for example
`Send: the fee line shows before the amount is typed`. Sign your commits off (`git commit -s`) to
certify the [DCO 1.1](https://developercertificate.org/).

## Translations

The app speaks English, German, Polish, Russian, Chinese and Thai. Corrections from native
speakers are especially welcome: open an issue or a merge request against the ARB file.

The full rules are in
[CONTRIBUTING.md](https://github.com/BTLabsUK/wallet-for-epic/blob/main/CONTRIBUTING.md); the
project follows the [Contributor Covenant](https://github.com/BTLabsUK/wallet-for-epic/blob/main/CODE_OF_CONDUCT.md).
