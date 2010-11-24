When releasing a project, it's a good idea to do so from a fresh clone, because it absolutely guarantees that your local tree is the same as that which will be cloned by your users; this helps ensure build reproducibility.  Of course it is not a requirement to build from a fresh repository; merely a recommendation for safety's sake.

If you do not perform a fresh clone, be sure include the `clean` when building, e.g. `gradle clean build`

----

Go back to [[release your project]]
