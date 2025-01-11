# Overview

## Purpose

This wiki describes the `sink` playbook that provides manual runbooks for deploying the web application to Cloudflare Pages.

## Audience

The audience for this document includes:

* DevSecOps who will install, build, configure, deploy and update the web application to Cloudflare Pages.

## Why `sink`?

1. Previously, there may be limitations to using SaaS URL shorteners, such as maximum links per day.
2. You can shorten an unlimited number of URLs.
3. You can personalize your URL slugs and case sensitivity.
4. You can set expiration dates for your links.
5. You can deploy the code using CI/CD to Cloudflare Pages.
6. You can use a backend storage using Cloudflare Worker KV.
7. You can use Cloudflare's free tier for hosting both your web application and backend storage.

## Limitations

* Cloudflare Analytics Engine is a premium feature, and you may not be able to view analytics for any links.

## Workflow

This project uses several methods and products to optimize your workflow.

- Uses an open-source Nuxt.js web application (**ccbikai/Sink**) to shorten and save URL links.
- Uses a version control system (**GitHub**) to track your changes and collaborate with others.
- Uses a Cloud CI/CD pipeline (**Cloudflare Pages**) to build and deploy a Nuxt.js web application.
- Uses a Cloud Storage (**Cloudflare Worker KV**) to read, write and key-value pairs.
- Uses a Cloud Domain Name Server (**Cloudflare DNS**) to manage a custom domain.

## Provenance

1. Forked from [Source Project][r01].

    * Date: `11-Jan-2025`.
    * Commit: [8731baa][r02].
    * Release: `v0.1.8`.
    * License: `APGL-3.0 license`.

2. Deployed [Forked Project][r03].

    * Date: `11-Jan-2025`.
    * Commit: [8731baa][r02].
    * Branch: `master`.
    * GitHub Documentation: [Wiki][r04].
    * Cloudflare Page: [sink-9n9.pages.dev][r06].

[r01]: https://github.com/ccbikai/Sink
[r02]: https://github.com/ccbikai/Sink/commit/8731baa3025038ec3348eb3085a41362ab27a8ea
[r03]: https://github.com/dennislwm/sink
[r04]: https://github.com/dennislwm/Sink/wiki
[r06]: https://sink-9n9.pages.dev
