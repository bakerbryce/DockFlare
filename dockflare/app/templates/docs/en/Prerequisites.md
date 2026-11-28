# Prerequisites

Before you begin, ensure you have the following:

* **Docker & Docker Compose:** DockFlare is a Docker-based application, so you'll need both Docker and Docker Compose installed on your system.
* **A Cloudflare Account:** You'll need a Cloudflare account to manage your domains and create API tokens.
* **Your Cloudflare Account ID:** Copy it from the dashboard using the steps below.
* **The Zone ID:** Each domain in Cloudflare has a unique Zone ID that you will need.
* **A Cloudflare API Token:** Follow the dashboard or API instructions below.

## Find your Cloudflare account and zone IDs

1. Open the [Cloudflare dashboard](https://dash.cloudflare.com/) and select the account DockFlare will use.
2. Select **Search**, or press **Cmd+K** (macOS) / **Ctrl+K** (Windows/Linux) from any page.
3. Search for `Copy account ID` and select that result to copy the ID. Use this value for DockFlare's Account ID and `CF_ACCOUNT_ID` in the API example below.

Alternatively, open **Workers & Pages**, locate **Account Details**, and use the copy button next to **Account ID**.

For a zone ID, select the domain, open its **Overview** page, and find the **API** section near the bottom. Copy **Zone ID** for DockFlare and `CF_ZONE_ID`; this section also has an **Account ID** copy button. Each domain has its own zone ID.

See [Cloudflare's current account and zone ID instructions](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/).

## Create a Cloudflare API Token

Create a dedicated token for DockFlare and restrict DNS access to the domains it will manage. These steps use the account-token policy editor observed in November 2026. Cloudflare's editor uses **Edit**, while the review screen and API call the same access **Write**.

### Create the token in the dashboard

1. Select your Cloudflare account, then open **Settings → Account API tokens → Create Token**.
2. Set **Token name** to `dockflare`. Under **Permission policies**, choose **Start from scratch**.
3. Leave the resource selector on **Entire Account** and select only the account permissions below. This scopes those permissions to the selected account; it does not grant every account permission.

| Editor category | Permission row | Select | Why DockFlare needs it |
| --- | --- | --- | --- |
| Cloudflare One / Zero Trust | Cloudflare One Connector: cloudflared | Edit | Create and manage tunnels, their configuration, and connector tokens. |
| Cloudflare One / Zero Trust | Access | Edit | Manage Access applications and policies protecting services. |
| Cloudflare One / Zero Trust | Access: Organizations, Identity Providers, and Groups | Edit | Configure Access organization resources and authentication providers/groups. |
| Cloudflare One / Zero Trust | Access: Service Tokens | Edit | Manage credentials for service-to-service Access authentication. |
| Account & Billing | Account Settings | Read | Read account metadata and membership information. |

4. Choose **Add policy** to start a second policy. Select **Specified Domains**, then choose only the domains DockFlare will manage. Expand **DNS & Zones** and select:

| Permission row | Select | Why DockFlare needs it |
| --- | --- | --- |
| DNS | Edit | Create, update, and remove DNS records for services. |
| Zone | Read | Discover and identify the selected zones. |

5. Close the policy editor. Set **Token expiration** to suit your rotation schedule; replace the token in DockFlare before it expires. Use **No expiration** only if you intend to manage its lifetime yourself.
6. Configure **Client IP address filtering** only if DockFlare has a stable public outbound IP. See the limitation below.
7. Select **Review token** and check both policies and their resource scopes. Then select **Create token**, store the token value securely, and enter it in DockFlare's setup wizard. The token ID is not the secret value.

**Choose the connector-specific permission:** use **Cloudflare One Connector: cloudflared → Edit** rather than **Argo Tunnel (Legacy) → Edit** or the broader **Cloudflare One Connectors → Edit**. Cloudflare currently accepts the connector-specific permission for tunnel creation, configuration, and token retrieval. The legacy row reviews as `Cloudflare Tunnel Write`; its label alone does not establish a retirement date. See [Cloudflare's tunnel API setup guide](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel-api/).

**Access naming:** the editor row **Access → Edit** reviews as `Access: Apps and Policies Write`. Do not substitute only **Access: Apps**, which omits policies. Select **Edit** for write operations without adding separate Read or Revoke selections. Avoid the full-access and bulk-selection templates.

### Optional Email Suite permissions

The policies above cover core DockFlare. Only if enabling Email Suite, also add account-level `Workers Scripts:Write`, `Workers KV Storage:Write`, `Workers R2 Storage:Write`, and `Email Routing Addresses:Write`, plus zone-level `Email Routing Rules:Write`. Keep zone permissions limited to the relevant domains. See [Email prerequisites](Email-Prerequisites.md) for the remaining service requirements.

### Client IP address filtering and DDNS

Token filters currently accept literal IP addresses/CIDR ranges, not DDNS hostnames or reusable Cloudflare IP Lists. Updating a DNS hostname or list will **not** update the token filter. A changing public IP requires separately updating the token restriction through the API, or using a fixed outbound IP. Otherwise, leave filtering unset to avoid blocking DockFlare after an IP change. See the [hostname and reusable-list feature request](https://community.cloudflare.com/t/support-hostnames-and-reusable-ip-lists-in-api-token-ip-filters/985547) and [Cloudflare's account-token restriction schema](https://developers.cloudflare.com/api/resources/accounts/subresources/tokens/methods/update/).

### Create an account-owned token through the API

If you already have an **account-owned token** authorized to create tokens, use it as a separate provisioning credential. It needs **Account API Tokens → Edit** (`Account API Tokens Write`) on the target account and authority to grant the requested permissions. Do not add token-management permissions to the resulting DockFlare token or give DockFlare the provisioning credential.

This example requires Bash, `curl`, and `jq`. Set `CF_ACCOUNT_ID`, `CF_ZONE_ID`, and `CF_TOKEN_CREATOR` securely in your environment. It looks up selectable permission IDs by their current API names and scopes rather than hard-coding IDs. If a name is unavailable or ambiguous, it stops instead of substituting broader access.

```bash
set -euo pipefail
: "${CF_ACCOUNT_ID:?Set your Cloudflare account ID}"
: "${CF_ZONE_ID:?Set the zone ID for one domain DockFlare will manage}"
: "${CF_TOKEN_CREATOR:?Set your existing account-owned provisioning token}"

umask 077
work_dir=$(mktemp -d)
trap 'rm -rf "$work_dir"' EXIT
token_api="https://api.cloudflare.com/client/v4/accounts/${CF_ACCOUNT_ID}/tokens"

curl --silent --show-error --fail-with-body \
  -H "Authorization: Bearer ${CF_TOKEN_CREATOR}" \
  "${token_api}/permission_groups" > "$work_dir/groups.json"

jq -e --arg account "$CF_ACCOUNT_ID" --arg zone "$CF_ZONE_ID" '
  def permission($name; $scope):
    [.result[] | select(.name == $name
      and .is_selectable == true
      and (.scopes | index($scope)) != null)]
    | if length == 1 then {id: .[0].id}
      else error("Expected one selectable permission: " + $name)
      end;
  if .success != true then error("Permission lookup failed") else
  . as $catalog
  | "com.cloudflare.api.account" as $account_scope
  | "com.cloudflare.api.account.zone" as $zone_scope
  | {
      name: "dockflare",
      policies: [
        {
          effect: "allow",
          resources: {($account_scope + "." + $account): "*"},
          permission_groups: [
            "Cloudflare One Connector: cloudflared Write",
            "Account Settings Read",
            "Access: Apps and Policies Write",
            "Access: Organizations, Identity Providers, and Groups Write",
            "Access: Service Tokens Write"
          ] | map(. as $name | $catalog | permission($name; $account_scope))
        },
        {
          effect: "allow",
          resources: {($zone_scope + "." + $zone): "*"},
          permission_groups: ["Zone Read", "DNS Write"]
            | map(. as $name | $catalog | permission($name; $zone_scope))
        }
      ]
    }
  end
' "$work_dir/groups.json" > dockflare-token-request.json
```

Review `dockflare-token-request.json` before continuing. The example grants the seven core permissions for one account and one zone, with no IP filter or expiration. To manage more domains, add their zone resource keys to the zone policy. If needed, add `expires_on` as a UTC timestamp and `condition.request_ip.in` as an array of literal CIDRs (IPv4 `/32` or IPv6 `/128` for individual addresses).

After reviewing the payload, create the token:

```bash
umask 077
curl --silent --show-error --fail-with-body \
  -X POST "https://api.cloudflare.com/client/v4/accounts/${CF_ACCOUNT_ID}/tokens" \
  -H "Authorization: Bearer ${CF_TOKEN_CREATOR}" \
  -H 'Content-Type: application/json' \
  --data-binary @dockflare-token-request.json > dockflare-token-response.json

jq -e '.success == true and (.result.value | type == "string" and length > 0)' \
  dockflare-token-response.json > /dev/null
```

The private response file contains the secret in `result.value`. Transfer that value to your secret store and DockFlare, then remove the response file when no longer needed. Keep it out of Git and logs. The provisioning token remains separate. This changes no existing token and should be run only once per intended new token.

API references: [List account-token permission groups](https://developers.cloudflare.com/api/resources/accounts/subresources/tokens/subresources/permission_groups/methods/list/), [Create an account-owned token](https://developers.cloudflare.com/api/resources/accounts/subresources/tokens/methods/create/), and [permission names](https://developers.cloudflare.com/fundamentals/api/reference/permissions/).
