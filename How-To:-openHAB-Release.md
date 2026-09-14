# What has to be done

This page will summarize the steps needed to be done, when a new openHAB version is released.

1. Rename the `final-stable` branch to `final-${last_stable_version}` in the openhab-docs repo
1. Rename the `final` branch to `final-stable`
1. Create a new `final` branch from `final-stable`
1. Create the archived website for the former stable version:

    1. Configure DNS & CloudFlare for the `v${last_stable_version}.openhab.org` domain (e.g. `v32.openhab.org`). It should point to `openhab-v{last_stable_version}.netlify.app`
    1. On Netlify, on the main page (_Team Overview_), click the _Add new site_ button then _Import an existing project_
    1. Click the _GitHub_ button, authorize Netlify on GitHub if asked
    1. Change the organization dropdown to _openhab_ and choose the _website_ repository
    1. Fill out the details:

        * Project name: `openhab-v${last_stable_version}`, e.g. `v51.openhab.org`
        * Branch to deploy: `main`
        * Base directory: leave blank
        * Build command: `npm run build`
        * Publish directory: `vuepress`
        * Click _Show advanced_ and add the following environment variables:

             - `NODE_OPTIONS`: `--max_old_space_size=16000`
             - `NODE_VERSION`: `14.15.2`
             - `OH_DOCS_VERSION`: `final-${last_stable_version}.x` (e.g. `final-3.2.x`)
    1. Click _Deploy site_
    1. Back in _Site overview_: Click _Domain settings_ then _Add custom domain_ (or _Add domain alias_), type in the custom domain (`v{last_stable_version}.openhab.org`). The message will be somewhat confusing but click on `Add domain` anyway
    1. After the site is properly built and accessible under the custom domain, still in _Site settings_, under _Build & Deploy_, in the _Build settings_ section, click _Edit Settings_ and choose _Stop builds_ (the archived websites will only be built on demand) then _Save_.

1. Change the info in the frontmatter in the `download/README.md` file on the [website repository](https://github.com/openhab/website). Add the new former stable version under `previousVersions`, comment out the `currentMilestoneVersion` (as there's no current milestone just after a release), and update the stable and snapshot version numbers. That will trigger another build of the main and "next" versions of the website.
1. Cherry-pick the frontmatter change in the `download/README.md` file to the `v51` branch on the [website repository](https://github.com/openhab/website). REMOVE THIS STEP WITH THE 5.3 RELEASE!
1. 5.3 RELEASE ONLY: Reconfigure www.openhab.org on Netlify to build from the main branch instead of v51 of the [website repository](https://github.com/openhab/website).
1. Update the `/link/docs-src/x.x.x/*` redirects in the Netlify [_redirects](https://github.com/openhab/website/blob/main/.vuepress/_redirects) file to adjust to the `final(-*)` branch changes.

***

**Glossary:**

* `final-stable` is the branch for current release
* `final` is the branch for the current snapshot version

