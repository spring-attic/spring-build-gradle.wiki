When releasing a project, it's a good idea to do so from a fresh clone, because it absolutely guarantees that your local tree is the same as that which will be cloned by your users; this helps ensure build reproducibility.  Of course it is not a requirement to build from a fresh repository; merely a recommendation for safety's sake.

It's also a good idea to clone into a new directory separate from the one you usually work on.  i.e., don't `rm -rf` your current repository and create a new clone in its place.  This is for two reasons: (1) Eclipse/STS may be running and expecting those directories to be there.  When it sees the metadata is gone, a number of problems can occur (2), and more importantly, any local branches, stashes, etc in your repository will be wiped out!  Simply clone into a brand new directory somewhere else, and perform the release from there.

If you choose not to perform a fresh clone, be sure include the `clean` when building, e.g. `gradle clean build`


----

Go back to [[release your project]]
