# Security

Report vulnerabilities privately to the authorized PAIGE security or product owner using the existing internal coordination channel. Redact credentials and tenant data before attaching evidence.

Keep production data, tokens, signing keys and private build artifacts out of Git. Use authorized, scoped secret storage and separate product and environment grants. Review current app and collaborator access before source transfer. Require a protected pull request, independent review and successful required checks before merging. Keep sensitive reports and supporting evidence in approved private channels.

Use synthetic credentials for all tests and evidence. Keep credentials out of telemetry, workflow output, logs and receipts. Scope device grants and recovery, and document revocation and key-custody boundaries.

When dependencies are approved, record their source and licensing, pin versions, commit the applicable lockfiles, and run the qualified dependency and secret checks for the chosen stack. Review application and automation privileges, compatibility and recovery before release.
