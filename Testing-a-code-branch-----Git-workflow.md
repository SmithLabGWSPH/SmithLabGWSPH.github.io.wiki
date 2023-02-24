This page describes how to test a code branch from GitHub on your local Git copy.   It assumes you have set your local computer up for site maintenance as per the [Site Maintenance page (Step 1)](https://github.com/SmithLabGWSPH/SmithLabGWSPH.github.io/wiki/Site-maintenance#1-install-jekyll-locally).

### Fetch any new branches from GitHub

```git fetch```

### Check out the branch to test

```git checkout t1-tabs``` (use the name of the branch you'd like to test)

### Run the site locally

```bundle exec jekyll serve --livereload```

### Test the site

Evaluate for the changes you expect to be in this code branch.

### Put your local copy back to the `master` branch

```git checkout master```
