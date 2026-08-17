# Connect cvmor.com through Porkbun

Do this only after the repository has been uploaded and its GitHub Pages workflow has completed successfully.

## 1. Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
4. Enter `cvmor.com` under **Custom domain** and save.
5. When GitHub makes the option available, enable **Enforce HTTPS**.

## 2. Add Porkbun DNS records

In Porkbun, open **Domain Management → Details → DNS Records** for `cvmor.com`. Remove conflicting records for the blank/root host and `www`, then add:

| Type | Host | Answer / Value | TTL |
| --- | --- | --- | --- |
| A | *(blank)* | `185.199.108.153` | 600 |
| A | *(blank)* | `185.199.109.153` | 600 |
| A | *(blank)* | `185.199.110.153` | 600 |
| A | *(blank)* | `185.199.111.153` | 600 |
| CNAME | `www` | `CVMOR.github.io` | 600 |

Porkbun may display the blank host as `@`.

DNS changes can take time to propagate. Keep any GitHub domain-verification TXT record GitHub asks you to add.
