## Version release

1.  Create a release branch from `development`: `$ git checkout -b release-1.2.3`.
1.  Change version string in `package.json` and `src/version.js`. This is tested in the test suite.
1.  Build and test.
1.  Git commit: `$ git commit --all -m "v1.2.3 prerelease"`
1.  Merge to master: `$ git checkout master` and `$ git merge --no-ff release-1.2.3 -m "v1.2.3 release"`
1.  Merge release to development to avoid merge conflicts later: `$ git merge release-1.2.3 -m "merge back"`
1.  Remove the obsolete release branch: `$ git branch -d release-1.2.3`
1.  Create a signed tag: `$ git tag -a 1.2.3 -m "v1.2.3 name"`
1.  Push commits and tags: `$ git push && git push --tags`
1.  Publish to NPM: `$ npm publish`
1.  Switch back to development to avoid accidentally committing to master: `$ git checkout development`

See also [a successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/).

## Build

Run release build & tests:

    $ npm run build

Run debug build & tests:

    $ npm run build:dev

## Maintenance

Upgrade dependencies:

    $ npm install -g npm-check-updates
    $ ncu     # to view available upgrades
    $ ncu -u  # to upgrade