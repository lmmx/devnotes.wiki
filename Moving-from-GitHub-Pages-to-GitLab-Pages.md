It doesn't seem possible to enable the greyed out "enforce HTTPS" option for a custom
domain where the apex domain and a subdomain are separate GitHub Pages static sites,
as GitHub's `certbot` will only issue a single SSL certificate to the apex domain,
and there is no way to add a manually generated LetsEncrypt SSL certificate for
such a site.

It's been documented for the more trivial case of wanting
SSL certificates to cover the `www` subdomain, in [a long thread dating back
2 years](https://github.community/t/does-github-pages-support-https-for-www-and-subdomains/10360/)
on the GitHub Community support forum.

It is
[mentioned](https://github.community/t/does-github-pages-support-https-for-www-and-subdomains/10360/54?u=lmmx)
towards the end of this thread that GitLab Pages can be used instead of GitHub Pages, and will
even mirror a site directly from GitHub, and this seems a reasonable fix.


