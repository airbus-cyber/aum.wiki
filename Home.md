Welcome to the aum wiki!

# Development practices
We follow a simple branch model:
* master
* one branch per feature ongoing development

Branch master should be linear.
When a feature is complete, the branch is rebased with master and then linearly merged into master.

See https://gist.github.com/chalasr/fd195d83a0a01e4291a8, for a similar yet slightly different model.