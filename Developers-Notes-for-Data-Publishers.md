## Customisation

**Customisation files: `index.html, metadata.json, and images/*`**

Changes to customisation files should be made inside the main forked repo for your organisation, using generator.html as an aid (generator.html can be accessed at your current GitHub Pages URL).

If you spot anything that needs to be fixed or made more configurable, please fork this repo ([dataset-site-generator](https://github.com/openactive/dataset-site-generator/)) separately and create a pull request for that.

Any customisation made outside of these files and not pull-requested back upstream will need to be maintained by you.

## Updating your main fork

Files other than the Customisation files are updated upstream in [dataset-site-generator](https://github.com/openactive/dataset-site-generator/). To update your organisation's fork to the latest version, complete the following steps: 

1. Clone your fork
  ```
  git clone git@github.com:britishcycling-oa/britishcycling-oa.github.io.git
  cd britishcycling-oa.github.io
  ```

2. Add this upstream remote [dataset-site-generator](https://github.com/openactive/dataset-site-generator/
  ```
  git remote add upstream git@github.com:openactive/dataset-site-generator.git
  ```

3. Fetch from upstream
  ```
  git fetch upstream
  ```

4. Pull from upstream into your local master, and deal with any merge conflicts (hopefully none if the above customisation has been respected).
  ```
  git pull upstream master
  ```