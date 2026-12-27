# Video Studio 2 — GitHub Pages website

A static, English-language documentation site for the internal VS2 desktop tool. It includes an overview, terms, privacy policy and responsive styles. No build, backend, dependencies, JavaScript or login is required.

## Before publishing

1. Replace every `REPLACE_WITH_PUBLIC_CONTACT_EMAIL` in the three HTML files with a real, monitored support email you are willing to make public. Do not use a fake address.
2. Review the Terms and Privacy Policy against the actual VS2 source and operations, especially external AI services (if used), logging, file and token retention, deletion, sharing, grants and publishing controls. The supplied description is based on the stated internal desktop workflow and OAuth/Keychain design; it is not an independent audit or legal advice. Correct any differences and add disclosures where needed before use.
3. Update the last-updated date on both documents if you revise them. Do not publish secrets, tokens, .env files or your private VS2 source.
4. If another hosting provider is used, update the website hosting disclosure.

## Deploy for free using GitHub Pages

1. Sign in to GitHub and create a **public** repository called `vs2-website` at <https://github.com/new>. Initialize it with a README if desired.
2. Extract the ZIP. Upload the files **inside** the extracted folder into the repository root (index.html, terms.html, privacy.html, styles.css, README.md and .nojekyll). Use **Add file → Upload files**, then commit to the main branch. If the hidden .nojekyll file is not visible, create it separately; it is optional for these plain HTML files.
3. Open the repository **Settings → Pages**. Under Build and deployment, set Source to **Deploy from a branch**, select **main** and **/(root)**, and Save.
4. Wait for GitHub Pages to finish deploying. Use **Visit site** in Settings → Pages to obtain your actual public URL. Deployment may take up to ten minutes.
5. Open the home, terms and privacy URLs in an incognito window. Verify that they load without sign-in, display your correct contact address, and link to each other.

For a repository named vs2-website, the expected URL pattern (replace YOUR-GITHUB-USERNAME) is:

- Website: https://YOUR-GITHUB-USERNAME.github.io/vs2-website/
- Terms: https://YOUR-GITHUB-USERNAME.github.io/vs2-website/terms.html
- Privacy: https://YOUR-GITHUB-USERNAME.github.io/vs2-website/privacy.html

Copy the actual working URLs into the TikTok Developer Portal or other platform forms. If asked to verify website ownership, complete the platform's actual verification instructions. Do not claim domain or URL verification until confirmed.

## TikTok notes

This website honestly describes VS2 as an internal tool. It does not establish eligibility for TikTok's production app review, Content Posting API, Direct Post, domain verification or other approval. TikTok's app review guidelines exclude private/personal-use apps and apps still in development or testing. Keep sandbox testing separate from production approval. Do not conceal VS2's actual intended use or state. Keep the audit setting unknown until there is real evidence.

References:
- https://developers.tiktok.com/docs/en/app-review-guidelines
- https://developers.tiktok.com/docs/en/add-a-sandbox
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
