# Element Tech privacy policies

Privacy-policy website for Element Tech mobile apps, hosted on GitHub Pages.

## Structure

```text
.nojekyll
README.md
index.html
amazon.profit.cal/
    index.html
```

The homepage shows the business name and contact email without listing or linking to apps. Each app policy is available through its own stable URL.

## Deploy

Repository: https://github.com/element-dev-001/privacy-policy

1. Commit and push these files to the repository's `main` branch:

   ```powershell
   cd D:\MyProjects\privacy-policy
   git add .nojekyll README.md index.html amazon.profit.cal/index.html
   git commit -m "Add Element Tech privacy policy website"
   git push origin main
   ```

   If your branch is not `main`, use its actual name both in the push command and in Pages settings.

2. Keep the repository public to use GitHub Pages on GitHub Free. Do not upload app source, credentials, reports or customer files to this repository.
3. Open https://github.com/element-dev-001/privacy-policy/settings/pages
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/ (root)**, then click **Save**.
6. Wait for the Pages build/deployment to succeed. Check the repository's **Actions** tab if needed.
7. Open the policy URL in an incognito/private window and confirm that it loads without login before submitting it to Play Console.

Homepage: https://element-dev-001.github.io/privacy-policy/

Amazon Profit Calculator policy: https://element-dev-001.github.io/privacy-policy/amazon.profit.cal/

These URLs become active only after successful deployment. Paste the app-specific URL into Play Console > Policy and programs > App content > Privacy policy. Also link the policy from the app, for example from Settings.

## Add another app

1. Add a folder named after the new app's package, such as `your.app.package`.
2. Add an `index.html` containing a policy written for that app's actual data practices. Include its app name, developer, public support contact and effective date. Do not reuse another app's data claims without checking them.
3. Include `<meta name="robots" content="noindex, nofollow">` inside its `<head>`.
4. Commit and push the new folder to the publishing branch. GitHub Pages redeploys the site.
5. Use `https://element-dev-001.github.io/privacy-policy/your.app.package/` in that app and its store listing. Keep folder names stable to preserve existing URLs.

## Unlisted, publicly accessible pages

There is no app directory on the homepage. Pages ask supporting search engines not to index them using `noindex`. Do not add a sitemap listing app policies or block crawlers in robots.txt; crawlers need to read the noindex directive.

This does not restrict access: anyone can open, guess or share a URL, and the public repository exposes filenames and source. Google Play policies must be publicly accessible without login.

Support: elementtechnologies01@gmail.com

References: [GitHub Pages setup](https://docs.github.com/en/pages/quickstart), [Google noindex guidance](https://developers.google.com/search/docs/crawling-indexing/block-indexing), [Google Play policy requirements](https://support.google.com/googleplay/android-developer/answer/9859455).
