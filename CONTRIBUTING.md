# Reporting issues and maintaining PiesP projects

## Contribution policy

A single maintainer develops and reviews changes with AI assistance.
Report bugs and request features through GitHub Issues. Describe what
happened, what you expected and why it matters. External pull requests
and patches are not accepted. The maintainer decides what to implement
and release. Authorized automation may open internal pull requests.
Report vulnerabilities privately under the repository's security policy.
Reports do not guarantee implementation, individual support, or a timeline.
This policy does not restrict rights granted by the applicable license.

## Maintainer development

Use the target repository's development guide and supported environment.
Describe the user-visible problem, reproduction steps, expected result, and the
smallest relevant change. Keep unrelated cleanup and dependency upgrades out of
behavior fixes. Include the checks you ran and any skipped or unavailable scope.

For automation changes, follow the [ownership, command catalog and migration
rules](MAINTENANCE_POLICY.md#automation-ownership). Use the target project's
existing documentation and command surfaces for its implementation details.

For design or ownership changes, follow the [contract-refresh and evidence
rules](MAINTENANCE_POLICY.md#design-and-contract-changes): verify the current
contract, compare viable options and reconcile documentation with the tested
result, including a justified retain decision or explicit remaining work.
Adopt the [composition and behavioral-contract policy](MAINTENANCE_POLICY.md#composition-and-behavioral-contracts)
for product architecture, with explicit collaborator ownership and narrow
native/framework boundary exceptions. A maintainer-selected migration does not
require a pre-existing defect; compare implementations that meet its scope.

Product-specific requirements remain in each repository: browser compatibility
and emitted artifacts, Windows file safety and source-bound candidate evidence,
and supported game builds and translation source hashes. Never bypass those
requirements to make a shared process uniform.

Do not include credentials, private media, local paths, or raw security
reproduction details in public reports. Follow the repository's SECURITY.md for
vulnerabilities. The maintainer reviews changes and validation before integration.
