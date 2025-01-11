# Execution

## Deploy your project to a new Cloudflare Page

Ensure you have performed all the [Installation][r01] runbooks.

This runbook should be performed by the DevSecOps.
<details><summary>Click here to Deploy your project to a new Cloudflare Page.</summary><br>

1. Login to your Cloudflare account.
2. Navigate to Compute (Workers) > [Workers & Pages][r02].
3. Click Create > Pages > Connect to Git.
  * GitHub account: `<your GitHub account>`.
  * Select a repository: `<your source project>`.
4. Click Begin Setup.
  * Project name: `<your pages name>`.
  * Production branch: `master`.
  * Under Build settings.
    * Framework preset: `Nuxt.js`.
    * Build command: `npm run build`.
    * Build output directory: `dist`.
5. Click Environment variables (advanced) > Click Add variable.
  * `NUXT_CF_ACCOUNT_ID`: `<your Cloudflare Account ID>`.
  * `NUXT_CF_API_TOKEN`: `<your Cloudflare API Token`>.
  * `NUXT_SITE_TOKEN`: Set a secure string (minimum 8 characters) for your web application.
6. Click Save and Deploy.
7. This will deploy your web application (without any bindings) to a Cloudflare Page.

After the deployment has passed, however you will not be able to load the web application successfully until you create your bindings in the next runbook.

</details>

## Create your bindings Post-deployment

Ensure you have performed the previous [Deploy](#deploy-your-project-to-a-new-cloudflare-page) runbook.

This runbook should be performed by the DevSecOps.
<details><summary>Click here to Create new bindings Post-deployment.</summary><br>

1. Navigate to Compute (Workers) > [Workers & Pages][r02].
2. Your previous deployment should appear as a widget > Click View details.
3. Expand Build settings > Click project Settings.
4. Scroll down to Bindings > Click Add > Select KV namespace.
  * Variable name: `KV`.
  * KV namespace: `<your KV namespace>` (For example: `kv_link`).
  * Click Save.
5. Under Bindings > Click Add > Select Workers AI.
  * Variable name: `AI`.
  * Click Save.
6. Under Bindings > Click Add > Select Analytics engine (premium feature).
  * Variable name: `ANALYTICS`.
  * Dataset: `sink`.
7. Navigate to Compute (Workers) > [Workers & Pages][r02].
8. Your previous deployment should appear as a widget > Click View details.
9. Click Manage Deployment > Click Retry deployment to apply the new bindings.

Your web application can still function without the bindings for Analytics engine, however you will not be able to view analytics for any links.

</details>

## Add your custom Cloudflare domain

Ensure you have performed the previous two runbooks.

This runbook should be performed by the DevSecOps.
<details><summary>Click here to Add your custom Cloudflare domain.</summary><br>

1. Navigate to Compute (Workers) > [Workers & Pages][r02].
2. Your previous deployment should appear as a widget > Click View details.
3. Expand Build settings > Click project Settings.
4. Select tab Custom domains > Click Setup a custom domain.
  * Domain: `<your custom domain>` (For example: `link.mydomain.icu`).
5. Click Continue > Click Activate domain.
6. Verify that the web application loads successfully by navigating to your custom domain.
  * Your web application password was set in environment variable `NUXT_SITE_TOKEN`.

Cloudflare will automatically add a new DNS record when activating your custom domain for your project’s site.

</details>

[r01]: Installation
[r02]: https://dash.cloudflare.com/d29185dd7d7641fac111a81e44bfa44d/workers-and-pages
