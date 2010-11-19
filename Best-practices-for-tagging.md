It is a common practice for git-based projects to tag releases with a leading 'v', e.g.

* v0.9
* v1.0
* ...

[[Spring project versioning]] is based on a dotted notation with four places, so our tags should look as follows:

* v1.0.0.M1
* v2.0.0.RC1
* v2.0.1.RELEASE
* ...

The presence of a leading 'v' helps to distinguish version tags from other kinds of tags in the project.  This practice is not strictly required i.e., nothing depends on it, but it is recommended for consistency across Spring projects and predictability for those familiar with git conventions.