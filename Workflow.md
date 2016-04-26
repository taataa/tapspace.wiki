## Version release

1.  Create a release branch from `development`: `$ git checkout -b release-1.2.3`.
2.  Change version string in `package.json` and `src/version.js`. This is tested in the test suite.
3.  Build and test.
4.  Git commit: `$ git commit --all -m "v1.2.3 release"`
5.  Merge to master: `$ git checkout master` and `$ git merge --no-ff release-1.2.3 -m "Release 1.2.3"`
6.  Create a signed tag: `$ git tag -a 1.2.3 -m "v1.2.3 name"`
7.  Push commits and tags: `$ git push && git push --tags`
8.  Remove the obsolete release branch: `$ git branch -d release-1.2.3`
9.  Publish to NPM: `$ npm publish`
10.  Switch back to develop to avoid accidentally committing to master: `$ git checkout development`  

See also [a successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/).
