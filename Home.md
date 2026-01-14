## development

This repository is a fork of the Coldfront project at [coldfront/coldfront](https://github.com/coldfront/coldfront).

### repository workflow
We will use [github flow](https://docs.github.com/en/get-started/using-github/github-flow) for our repository workflow. the `main` branch will always be deployable and will be the branch that we develop against.
 
Development work will happen in feature branches that are pulled in to `main` via pull requests. a release will be created once that feature is complete and tested, or once a few features have been completed, as we decide.
 
Tagged releases will go to stage. Once we are comfortable with the release we will deploy that release to prod.  Since coldfront remote tags don't get pulled in to our fork, we can tag our releases as we wish and will reflect our local development cycle, rather than the upstream cycle.

To pull in upstream changes, create a new branch from upstream `main` in this repository and open a PR against the local `main` branch. This must be done on a regular basis to avoid excessive drift from the project. Potentially, we could do this after every upstream release.

### submitting changes to upstream
Typically, feature branches will branch from our local `main`, not the upstream `main`, making it difficult to create a sensible PR against the upstream repository. One strategy for dealing with this maybe be to rebase feature branches on to the upstream `main` branch before submitting the PR. Further exploration and testing is necessary.
