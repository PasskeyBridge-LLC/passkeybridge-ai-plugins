# PasskeyBridge plugin for Cursor

Connects Cursor to the PasskeyBridge remote MCP server at `https://mcp.passkeybridge.io/mcp`. All 11 tools are read-only. PasskeyBridge is an identity threat response service: https://passkeybridge.io

## Requirements

- A PasskeyBridge organization.
- The person who connects must be an administrator of that organization with a passkey registered in PasskeyBridge. The consent page asks for a fresh passkey check before it approves the connection.

## Install

From the Cursor Marketplace: open the PasskeyBridge plugin page in the [Cursor Marketplace](https://cursor.com/marketplace) and install it.

With an install link (opens Cursor and adds the server):

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=passkeybridge&config=eyJ1cmwiOiJodHRwczovL21jcC5wYXNza2V5YnJpZGdlLmlvL21jcCJ9
```

By hand, add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "passkeybridge": {
      "url": "https://mcp.passkeybridge.io/mcp"
    }
  }
}
```

## Connect

1. Cursor opens the PasskeyBridge sign-in page in your browser. Sign in.
2. The consent page shows the client's name, the host it returns to and what it may read. Select **Approve with passkey** and confirm with your passkey.
3. The browser returns to Cursor and the PasskeyBridge tools are available.

Authentication is OAuth 2.1 with PKCE (S256) and dynamic client registration. Scopes: `pkb.read`, `offline_access`. No API key or client secret is needed.

An approval lasts at most 90 days. Any administrator can revoke it in PasskeyBridge under **Settings, AI connectors**. Every approval, tool call and revocation is written to your organization's audit log.

## Tools

| Tool | What it returns |
|---|---|
| `pkb_get_signal_summary` | Returns aggregate counts of identity signals PasskeyBridge processed for your organization over a time window, by event type, by result and by processing status. Aggregates only; individual events and users are not returned. |
| `pkb_list_audit_events` | Lists recent audit-log entries for your organization: when, which action, actor type, resource type and result. Does not return user identities, IP data or free-text details. Newest first. |
| `pkb_list_alerts` | Lists alerts that fired for your organization's alert rules, with severity, time, channel type, the measured value and whether each was acknowledged. |
| `pkb_get_posture_findings` | Returns findings from your organization's most recent identity-provider posture scan: check, category, severity, status, score impact and remediation guidance. Evidence details are not returned. |
| `pkb_get_tls_cert_posture` | Returns the latest TLS certificate check for each verified hostname your organization enrolled. A critical finding means a certificate authority key in the chain is ECDSA P-256, which Chrome rejects from 2027-03-15 00:00 UTC. Advisory findings cover a P-256 or RSA-2048 leaf. When the check is off, available is false and the lists are empty. No address is returned. |
| `pkb_get_passkey_coverage` | Returns organization-level counts and percentages describing passkey coverage among your organization's PasskeyBridge members: how many have no passkey, exactly one, or two or more, how many have no synced passkey, and how many have confirmed recovery guardians, plus whether hosted passkey relying parties are configured. Aggregates only; no member is identified. Counts from 1 to 4 are withheld (returned as null), as is any count that would reveal one by subtraction, and every count is withheld when the organization has fewer than 5 active members. |
| `pkb_list_pending_recovery_requests` | Lists account-recovery requests in your organization that are waiting for guardian approval: status, approvals received versus required, age and time until expiry, with opaque request references. Does not identify the account owner or any guardian. When 1 to 4 requests are pending, the count and the list are withheld. |
| `pkb_get_service_status` | Reports whether the PasskeyBridge API is currently healthy. Returns an overall status, the API version and a timestamp. Contains no customer data. |
| `pkb_get_credential_status` | Looks up the current status of PasskeyBridge-issued verifiable credentials by credential ID: active, revoked, suspended, expired or unknown. Returns status metadata only, with no personal data. unknown means the ID is not in the registry. Results may be up to 60 seconds old. |
| `pkb_resolve_did` | Resolves a PasskeyBridge DID document to obtain public keys for verifying PasskeyBridge-signed credentials and checkpoints. Accepts a tenant slug, a did:web:passkeybridge.io DID, a did:key DID, or nothing for the platform DID. DIDs on other domains are not resolved. A key value of _pending_provisioning_ is a placeholder. |
| `pkb_get_chain_checkpoint` | Fetches the latest or a specific signed PasskeyBridge audit-chain checkpoint and its verification recipe. Output is a signed statement and hashes, with no event contents and no personal data. The server does not verify the signature itself. |

## Example prompts

- List PasskeyBridge alerts from the last 30 days that have not been acknowledged.
- Which PasskeyBridge posture findings are high severity, and what remediation is suggested?
- How many of our PasskeyBridge members have only one passkey, and what percentage is that?

## Privacy and data

The tools never return names, email addresses, phone numbers, IP addresses or user IDs. Passkey coverage and recovery counts from 1 to 4 are withheld.

- Privacy policy: https://passkeybridge.io/privacy
- Terms of service: https://passkeybridge.io/terms
- Security: https://passkeybridge.io/security

## Support

- Support: support@passkeybridge.io (https://passkeybridge.io/contact). Mon to Fri, 9 AM to 6 PM ET; we respond within one business day.
- Security reports: security@passkeybridge.io

## License

MIT. See [LICENSE](LICENSE).
