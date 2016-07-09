## Customisation

Customisation files: index.html, metadata.json, and images/*

Changes to customisation files should be made inside this repo. If you spot anything that needs to be fixed or made more configurable, please fork [dataset-site-generator](https://github.com/openactive/dataset-site-generator/) separately and create a pull request for that.

Any customisation made outside of these files will need to be maintained by you.

## Updating this fork

Files other than the Customisation files are updated upstream in [dataset-site-generator](https://github.com/openactive/dataset-site-generator/). To update this fork to the latest version, complete the following steps: 

1. Clone this repository
`git clone git@github.com:britishcycling-oa/britishcycling-oa.github.io.git`
`cd britishcycling-oa.github.io`

2. Add the upstream remote [dataset-site-generator](https://github.com/openactive/dataset-site-generator/
`git remote add upstream git@github.com:openactive/dataset-site-generator.git`

3. Fetch from upstream
`git fetch upstream`

4. Pull from upstream into your local master, and deal with any merge conflicts (hopefully none if the above customisation has been respected).
`git pull upstream master`
