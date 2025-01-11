# Installation and Configuration

## Fork the source project

This runbook should be performed by the DevSecOps.
<details><summary>Click here to Fork the source project.</summary><br>

1. Navigate to the source GitHub project [ccbikai/Sink][r01].
2. Create a new fork.
3. This allows you to manage and deploy your own Nuxt.js web application.

</details>

## Create a new Cloudflare API Token

This runbook should be performed by the DevSecOps.
<details><summary>Click here to Create a new Cloudflare API Token.</summary><br>

1. Login to your Cloudflare account.
2. Navigate to My Profile > [API Tokens][r02].
3. Click **Create Token** > Under API token templates > Read analytics and logs > Click **Use Template**.
  * Under Permissions > Delete the row for Zone.Logs.Read > Click X.
  * Under Account Resources > Include your Account.
  * Under Zone Resources > Include Specific Zone > Select your custom Domain.
4. Click Continue to summary > Click **Create Token**.
5. Copy and keep secret your API Token.

</details>

## Create a new Cloudflare Storage KV

This runbook should be performed by the DevSecOps.
<details><summary>Click here to Create a new Cloudflare Storage KV.</summary><br>

1. Login to your Cloudflare account.
2. Navigate to Storage & Databases > [KV][r03].
3. Click Create > Enter the following details.
  * Namespace Name: `<kv_name>` (For example: `kv_link`).
4. Click Add.
5. This allows you to bind a KV namespace to your web application.

</details>

## Find your Cloudflare Account ID

This runbook should be performed by the DevSecOps.
<details><summary>Click here to Find your Cloudflare Account ID.</summary><br>

1. Login to your Cloudflare account.
2. Navigate to Websites > Select your domain name.
3. In the Overview page > Scroll down the right panel to Account ID.
4. Copy and keep your Account ID.

</details>

[r01]: https://github.com/ccbikai/Sink
[r02]: https://dash.cloudflare.com/profile/api-tokens
[r03]: https://dash.cloudflare.com/d29185dd7d7641fac111a81e44bfa44d/workers/kv/namespaces