# What has to be done

This page summarizes the steps that are needed for the documentation and the website when a new openHAB version is released.

The examples assume that 5.4.0 is released and 5.3 is the former stable version. Adjust the version numbers accordingly.

**Good to know before you start:**

* www.openhab.org is built from the `main` branch of the [website repository](https://github.com/openhab/openhab-website) and the `final-stable` branch of the [docs repository](https://github.com/openhab/openhab-docs).
  Every push to `final-stable` triggers a build, so updating this branch publishes the new docs. Therefore, create the archive first and keep the order of the steps.
* The `final` branch is updated every day at 04:00 UTC and with every push to `main` of the docs repository. It contains the docs from the `main` branches of all other repositories, e.g. the add-ons.
  Update `final-stable` soon after the release, before changes for the next version arrive in `final`. If there are already such changes, use the last commit of `final` before them.

## 1. Create the docs branch for the former stable version

Create the branch `final-5.3.x` from `final-stable` in the docs repository:

```shell
git fetch origin
git push origin origin/final-stable:refs/heads/final-5.3.x
```

## 2. Create the archived website for the former stable version

Do this before the version numbers are changed in step 4, so that the archive still shows the former version on its download page.

1. In CloudFlare, add a CNAME record for `v53.openhab.org` that points to `openhab-v53.netlify.app`, with the same settings as for the other archived versions.
1. On Netlify, add a new project, choose _GitHub_ under _Import a Git repository_ and authorize Netlify on GitHub if asked.
1. Change the organization dropdown to _openhab_ and choose the _openhab-website_ repository.
1. Fill out the details:

    * Project name: `openhab-v53`
    * Branch to deploy: `main`
    * Base directory: leave blank
    * Build command and publish directory: keep the suggested values, they are defined in the [netlify.toml](https://github.com/openhab/openhab-website/blob/main/netlify.toml) file
    * Environment variables: `OH_DOCS_VERSION` with the value `final-5.3.x`

1. Click _Deploy openhab-v53_.
1. Under _Domain management_, choose _Add a domain_ and _Add a domain you already own_, enter `v53.openhab.org`, then click _Verify_ and _Add subdomain_.
   Netlify may report at first that it could not provision a certificate. This usually resolves itself after some minutes.
1. Wait until the build is finished and check that the archive is accessible under the custom domain and shows the right version. Some pages may return a 404 error for a short time after the first deployment.
1. Under _Project configuration_ > _Developer settings_ > _Build settings_, click _Configure_, choose _Stopped builds_ and click _Save_. The archived websites are only built on demand.

## 3. Prepare a PR for the website

Create a PR for the website repository with the following changes, but do not merge it yet:

* In the frontmatter of [download/index.md](https://github.com/openhab/openhab-website/blob/main/download/index.md):

    * Update `currentVersion` (`5.4.0`) and `currentSnapshotVersion` (`5.5.0-SNAPSHOT`).
    * Comment out `currentMilestoneVersion`, as there is no current milestone just after a release.
    * Add the former stable version with its archived website to `previousVersions`.

* In [public/_redirects](https://github.com/openhab/openhab-website/blob/main/public/_redirects), adjust the `/link/docs-src/x.x.x/*` redirects, which Main UI uses to load its help texts:

    * `5.3.x` points to `final-5.3.x`
    * `5.4.x` points to `final-stable`
    * `5.5.x` (new) points to `final`

## 4. Publish the new version

1. The ruleset [push rules](https://github.com/openhab/openhab-docs/settings/rules) of the docs repository prevents force pushes to the `final*` branches. Remove `final*` from its target branches for the next step. `main` has to stay protected.
1. Set `final-stable` to the state of `final`. The former state is kept in `final-5.3.x`.

    ```shell
    git fetch origin
    git push --force-with-lease origin origin/final:refs/heads/final-stable
    ```

1. **Add `final*` to the ruleset again.**
1. Merge the website PR from step 3 right away, as the help texts in Main UI may be missing until then.

There is nothing to do for the `final` branch, it stays the branch for the next version.

## 5. Check the result

When the builds on Netlify are finished, check on www.openhab.org:

* The download page shows the new version and the former version is listed under the previous versions.
* The pages of the new add-ons are available.
* The redirects for Main UI work for the former, the new and the snapshot version, e.g. https://www.openhab.org/link/docs-src/5.4.x/docs/index.md.

***

**Glossary:**

* `final-stable` is the docs branch for the current release
* `final` is the docs branch for the current snapshot version
* `final-x.y.x` are the docs branches for former releases

**Archives of 5.2 and older:** Their docs still have the structure that was used before the migration to VitePress. The archive of 5.2 is therefore built from the `v51` branch of the website repository with the publish directory `vuepress`, so this branch must not be deleted.
