# Terraform provider for UniFi · Commitkin replay

[Commitkin](https://www.commitkin.com) runs the unchanged TestIpsSuppressionAlertsRoundTrip test against [the go-unifi demo](https://github.com/commitkin/demo-go-unifi). This independent historical replay is for maintainers of both projects.

Source comes from [the provider on August 24, 2026](https://github.com/ubiquiti-community/terraform-provider-unifi/tree/7150ba56da768627f0acbf01a8193c49eabdd1ec). All Go source, tests, go.mod and the MPL 2.0 license are unchanged. We included the root Go files and unifi tree, omitted release tooling, original workflows and unrelated materials, and completed go.sum with go mod download all using Go 1.27.5. That added 411 checksum lines without changing any requirements. The only workflow is the one downloaded from Commitkin.

    go test -run ^TestIpsSuppressionAlertsRoundTrip$ ./unifi

The test maps intrusion prevention alert suppression rules to SDK settings and back. Acceptance mode is off. There is no controller connection.

See [the original report and corrections](https://github.com/ubiquiti-community/terraform-provider-unifi/issues/486), [the working SDK pin](https://github.com/ubiquiti-community/terraform-provider-unifi/pull/498) and [the provider's CI gate](https://github.com/ubiquiti-community/terraform-provider-unifi/pull/487).
