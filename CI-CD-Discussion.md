# CI vs CICD
There seems to be no good way to deploy automatically to the CIQ Store, so even though we think of CI-CD as going together, this is really only going to be CI. Deployment will still be manual. Perhaps we can do the build online and generate the artifacts automatically, but actually deploying it onto the store is not an option.

# GitHub Actions
The way this works is that we get a brand new VM on it, that already has docker. The workflows are defined in `.github\workflows\*.yaml`

Inside each of these workflows, you can define when the workflow is run, and what the steps are. 

# Our Use case
We can run builds that clone and build the application, then fail the builds if the application fails to build _or_ the unit tests have failures. It also runs the unit tests.

# CI Policy
For all merges, we will require one successful build, on a watch of our choosing. For a build to be successful it should have successfully compiled and the unit tests run and passed.

# Next Steps
After [initial project gets comitted](https://github.com/JoeMeister007/DiscGolfTracker2/issues/1) the branch `topic/scratch/CICDTesting` should be based on and upgraded. This branch currently has the barebones of a CICD pipeline, but at present, since we don't have an app that can be run, the actual build & test parts cannot be validated