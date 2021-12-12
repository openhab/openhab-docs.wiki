# What has to be done

This page will summarize the steps needed to be done, when a new openHAB version is released.

1. Rename the `final-stable` branch to `final-${last_stable_version}` in the openhab-docs repo
1. Rename the `final` branch to `final-stable`
1. Create a new `final` branch from `final-stable`
1. Change the info in the frontmatter in the `download/README.md` file on the [website repository](https://github.com/openhab/website)