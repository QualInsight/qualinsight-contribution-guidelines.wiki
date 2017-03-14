### Guidelines overview

* in order to avoid style issues and ease PR reviews, your IDE must be configured with corresponding configuration files provided by this repository. This includes configuration for:
  * ``import`` order
  * code formatting (style)
  * code cleanup (save actions)
* if no configuration is provided for your preferred IDE, please contact us, we'll be happy to help you configure it correctly
* classes must respect the "single responsibility principle" (SRP)
* methods must be concise, i.e. method complexity should not be greater that 10
* class names and method names must be clear and informative
* use SonarLint frequently (see below)
* if you need to add a third party library, please first discuss with us in order to make sure that we agree on the library and on the version to be used.
* if you need to change a library version, please first discuss with us in order to make sure that we won't introduce compatibility issues

### Why do I have to use SonarLint ?

When submitting a PR, the PR triggers a Travis build which triggers in turn a ``sonarqube.com`` analysis. We do our best in order to have our projects pass SonarQube's quality gate and ask contributors to do the same and participate in this effort. The easiest way to do this is to install SonarLint plugin then use it with a default and up-to-date configuration in order to make sure that their contribution does not introduce quality issues.

Using SonarLint is not mandatory as long as:

* contributed code does not introduce new blocker issues
* contributed code does not indroduce new critical issues

Non comlpliant PRs won't be merged until detected issues are fixed.

[SonarLint](http://www.sonarlint.org) can be downloaded from the official website.
