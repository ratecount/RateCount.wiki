# SUMMARY
The general idea is this general sequence
* ISO Testing (isolation testing)
* Regression Testing
* User Acceptance Testing
* Sanity Testing

# VERSIONING
* vM.I.F.H
   * M=Major, I=Minor, F=Fix, H=HotFix
      * Example v1.1.2 signifies version 1, feature version 1 with bug fix 2
      * Example v1.1.2.1 same as above but with a hot fix applied.  
* Hot fixes are bugs that MUST be addressed in the currently released package.  Meaning it is addressing a blocker that is causing dysfunction in the product that must be fixed near term.
* Fixes as opposed to Hot Fixes are fixes that can be scheduled and are not blocking the product from being functional. 

# GIT BRANCHES and TAGS
The `master` branch is to **always** be in the state of production deployment.

TAGS will be used to signify versions and are normally associated the hash of a QA branch.

# GITHUB ISSUES
`N` == github issue number that is generated automatically by github when you create a new issue.
```
git checkout master
git branch issue-N
git checkout issue-N
-- work on issue-N
git push origin issue-N
```

# ISOLATION TESTING (aka ISO Testing)
This is where an individual issue is tested.  This issue will ultimately, if it passes iso testing, be merged into a qa branch.  The QA branch is where regression testing occurs.

# QA ISSUES
QA Branches signify the version of the desired product.  These branches, once the various issues scheduled to be within them, are used for **regression** testing.

Example: qa-v1.1.1 will, if it passed regression be merged into master and then a tag for `v1.1.1` will be made on the hash associated with the successful merge.

```
git checkout master
git branch qa-vN.N.N
git checkout qa-vN.N.N
git merge issue-N (repeat for the issues that are `scheduled` to be in this particular build.
git push origin qa-vN.N.N
```

# EXAMPLE LIFECYCLE
## Development
```
git checkout master
git pull origin master
git branch issue-2
git checkout issue-2
WORK...
git push origin issue-2
```
## Iso Test on dev.ratecount.com
This can also be done on qa.ratecount.com, just depends on resource and scheduling states.
```
# Login as `dev` to dev.ratecount.com
cd /var/www/dev.ratecount.com/public_html
git fetch
git checkout issue-2
```

## Regression Test
### Repo efforts
```
git fetch
git checkout master
git pull origin master
git branch qa-v1.1.1
git checkout qa-v1.1.1
git merge issue-2
git push origin qa-v1.1.1
```
## Release on qa.ratecount.com
```
cd /var/www/qa.ratecount.com/public_html
git fetch
git checkout qa-v1.1.1
```

## Acceptance Test Release
If Regression testing works out and RateCount Staff stake holders agree, then release to `acceptance test` so that the client may test.

### Repo Efforts
```
git fetch
git checkout master
git checkout qa-v1.1.1
git checkout master
git merge qa-v1.1.1
git log # note the most recent (aka top) {HASH}
git tag -a v1.1.1 -m 'v1.1.1 blah' {HASH}
git push origin master
git push --tags origin master
```
### Release to acceptance test
```
cd /var/www/act.ratecount.com/public_html
git fetch
git checkout v1.1.1
```

### Have Clients test
Not all clients need to test, perhaps the ones most affected by the new version.  Meetings will clarify the proper client testing.  Most likely you will import live production client data into the act db so the client can have a reasonable experience that is similar to production

## Production Release
### Repo Efforts
```
ssh to production
cd /var/www/prod.ratecount.com
git fetch
git checkout v1.1.1
```
### Sanity Test
Just to be safe, sanity test to verify that production will be fine.

### Notify Clients
Tell the clients of the new version.