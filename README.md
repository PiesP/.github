# PiesP community defaults

These files are intended for the public `PiesP/.github` repository.

One maintainer develops PiesP projects with AI assistance. Use each project's
GitHub Issues to report bugs or request features. Report vulnerabilities
privately. External pull requests and patches are not accepted.

The maintainer and authorized automation use protected pull requests.
The maintainer reviews proposed changes and decides what to merge.

GitHub applies [contribution](CONTRIBUTING.md), [support](SUPPORT.md), and
[security](SECURITY.md) guidance separately when a project lacks its own
corresponding file. The [shared issue forms](.github/ISSUE_TEMPLATE) provide
Bug report and Feature request. Defining valid templates or a chooser
configuration in a project's own `.github/ISSUE_TEMPLATE` directory replaces
the entire shared set, including the chooser configuration.

[`MAINTENANCE_POLICY.md`](MAINTENANCE_POLICY.md) records common operating
principles and the reasons for product exceptions. It is a reference, not a
settings sync or GitHub enforcement mechanism. Each project retains its own CI,
CODEOWNERS, Dependabot rules, formatter, security policy, release permissions,
Windows safety rules, and game compatibility checks.

[`WINDOWS_VALIDATION.md`](WINDOWS_VALIDATION.md) records the shared prepared-VM
operating contract. Each project's Windows guide owns its product checks and
release evidence; the VM controller remains local to the maintainer workspace.

The maintainer's local inventory compares six application settings profiles
and this documentation repository with GitHub. A separate public monitor also
covers the Probably Stolen distribution and the DSH fork, for nine repositories
in total. Monitoring does not extend the settings or release scope. The
read-only `check.py` and its `policy.json` stay in the maintainer workspace.
Review differences before any authorized settings change.

From that workspace, maintainers can use:

```bash
python3 .codex/maintenance/check.py --offline --output /tmp/maintenance-offline.json
python3 .codex/maintenance/check.py --output /tmp/maintenance-live.json
```

The live command reads GitHub through `gh api`; an unavailable query remains
unverified. Neither command is supplied by this repository.

GitHub's [default community file rules](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
require a public `.github` repository and explain file precedence. These
defaults do not appear in individual repository clones.

## License

The [MIT License](LICENSE) covers PiesP's original text and examples in this
README, the contribution and support guides, the maintenance policy, the Windows
validation guide, and the [browser qualification plan](plans/browser-rust-wasm-qualification.md).
It also covers the original summaries and structure of the plan's
[evidence file](plans/evidence/browser-optimization-components.json).
Linked projects, cited material, and referenced test inputs retain their own
license terms.
