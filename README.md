# IUK Project Lab portal refresh — local stage only

This responsive, dependency-free English portal links only to exact hostnames that returned HTTPS 200 on 2026-12-14, plus the known GitHub Pages catalog and Gumroad storefront. It includes explicit experiment/test caveats for each app. No JavaScript, fonts, external asset bundles, DNS records, CNAMEs, GitHub settings, or production files are changed.

`index.html` is a staging candidate; it has **not** been copied to the live repository or custom domain. Before any publishing, compare it to current live records and get review of ownership, links, product availability, and product rights. Since the apex origin responds with 521 and no MX is configured in Cloudflare, it must not be deployed onto the current apex until routing and mail are resolved.
