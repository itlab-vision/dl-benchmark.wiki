Before you start contributing you should
-----------------

- Make sure you agree to contribute your code under Apache 2.0 license.
- Make sure that nobody beat you into fixing or reporting the issue by doing
  a search on the Github [DLI issues page][dli-issues], and making sure
  that there isn't someone working on it. In the latter case you might provide
  support or suggestion in the issue or in the linked pull request.
- If you have a question about the software, then you should open up a question
  at the [disscution page][dli-discussions].

"Fork & Pull Request model" for code contribution
-----------------

1. Install Git client (for example, [Git SCM][git-scm], [GitHub Desktop][github-desktop]).
1. Register at GitHub. Create your fork of [DLI repository][dli-repo].
1. Choose a task for yourself. It could be a bugfix or some new feature.
1. Clone your fork to your computer.
1. Create a new branch (with a meaningful name) from the base branch you chose.
1. Modify/add the code following our [Coding Style Guide][coding-guide].
1. When you are done, push your branch to your GitHub fork; then create a pull request
   from your branch to the base branch. See [GitHub Guide][pr-github-guide] for details.

Making a good pull request
-----------------

1. Provide green smoke tests.
1. Provide green coding style checks.
1. Get approval from two maintainers or admins.

Testing and merging pull requests
-----------------

1. Please, try to implement smoke tests for the implemented feature or bug fix. Short information
   is represented [here][dli-wiki-tests].
1. Check correctness of coding style. Please, follow our [Coding Style Guide][coding-guide].


<!-- LINKS -->
[dli-issues]: https://github.com/itlab-vision/dl-benchmark/issues
[dli-discussions]: https://github.com/itlab-vision/dl-benchmark/discussions
[git-scm]: https://git-scm.com
[github-desktop]: https://desktop.github.com
[dli-repo]: https://github.com/itlab-vision/dl-benchmark
[coding-guide]: https://github.com/itlab-vision/dl-benchmark/wiki/CodingStyleGuide
[pr-github-guide]: https://help.github.com/articles/using-pull-requests
[dli-wiki-tests]: https://github.com/itlab-vision/dl-benchmark/wiki/Tests
