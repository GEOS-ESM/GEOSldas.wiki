**This page describes the protocol for submitting a GEOSldas pull request.**

## Step 0:  Open a GitHub "_issue_" 
Open a GitHub "_issue_" (i.e., **not** a "_pull request_"):
* Describe the planned feature, bug fix or other change.  
* Affix the appropriate GitHub labels.
* Assign the "_issue_" to the GEOSldas team lead.  

**Proceed with creating a "_pull request_" only after concurrence from the team lead.** 

This step ensures communication across the GEOSldas team and coordination with the GCM developers.  Be aware that some features or fixes have to wait while other priorities are addressed in the main development stream.

## Step 1:  Update your branch

Make sure your `GEOSldas` and `GEOSgcm_GridComp` branches are up-to-date with the respective "develop" branches.  

Use `git rebase` if you have never shared your branch with anyone, and have not yet pushed it to GitHub:

```script
% git checkout develop
% git pull origin
% git checkout <feature-branch>
% git rebase develop
```

Otherwise, use `git merge`:

```script
% git checkout develop
% git pull origin 
% git checkout <feature-branch>
% git merge develop
```
In either case, you need to [resolve conflicts](https://github.com/GEOS-ESM/GEOSgcm_GridComp/wiki/Resolving-conflicts), if any, and `commit` again.

## Step 2:  Verify zero-diff 

a) Conduct **GCM tests** described in the GEOSgcm_GridComp Wiki (required only if `GEOSgcm_GridComp` was modified):
* https://github.com/GEOS-ESM/GEOSgcm_GridComp/wiki/Zero-diff-changes
* https://github.com/GEOS-ESM/GEOSgcm_GridComp/wiki/How-to-Run-GEOS-Zero-Diff-Tests

b) Conduct **GEOSldas tests**:

* https://github.com/GEOS-ESM/GEOSldas/wiki/Nightly-Tests


## Step 3:  Create a pull request

Once your branch is verified as zero-diff, create the pull request:
* Reference the "_issue_" number (created in Step 0 above).
* If needed, add comments expanding on the original description of the "_issue_".
* Affix appropriate labels, including "0-diff". 

Check for merge conflicts.  If any, [resolve conflicts](https://github.com/GEOS-ESM/GEOSgcm_GridComp/wiki/Resolving-conflicts), if any, `commit` again, and push to GitHub.

**Mark the pull request as "ready for review" _only_ if all of the above steps have been completed.**

A **draft** pull request can be created at any time during the process to provide a forum for discussion and coordinated development.

Note: _The head of the develop branch may have changed by the time the GEOSgcm_GridComp and GEOSldas gatekeepers are ready to merge your pull request.  Usually this will not affect zero-diff changes, but you may be asked to merge the latest "develop" branch into your feature branch and repeat the verification steps above._


[TBD: REPLACE THE FOLLOWING WITH AN ABBREVIATED DESCRIPTION, OR SET UP A SEPARATE WIKI PAGE FOR GATEKEEPERS]

# Approval & Merge process

## 0. Automated tests
These are currently minimal, but we expect to implement aggressive testing in the future.    Until automated tests pass, CODEOWNERs and Gatekeepers will generally ignore the PR.

## 1. CODEOWNERs
Each CODEOWNER team will will inspect relevant code changes to ensure that the changes appear sensible and that implementation quality is acceptable.    CODEOWNERs  may request changes.   If nontrivial changes are required, the zero-diff verifications above will need to be repeated.  (And the automated tests will run again.)

## 2. Gatekeepers
The gatekeeper team will perform the following sequence of tests in order.  Once a given test fails, subsequent test will _not_ be performed.   Requestor will be notified of issues vi the PR.

1. 1-day free run (AMIP) with both baseline and feature executables  
   Verify all checkpoint/restart files between baseline and feature experiments are identical
2. 1-day REPLAY with both baseline and feature executables  
   Verify all checkpoint/restart files between baseline and feature experiments are identical
3. 1-day zero-increment REPLAY with feature executable  
   Verify all checkpoint/restart files between baseline and feature experiments are identical
4. Run regress script (regress/gcm_regress.j)  
   Verify "success" status from regress job


## 3. Gatekeeper approves the PR in GitHub
If all tests pass, the gatekeeper team performs the following sequence
   1. Click merge button
   2. Click confirm button
   3. Click delete branch button (deletes feature branch)

