### Overview

1. your IDE must be configured with corresponding configuration files provided by this repository in order to avoid style issues and ease PR reviews. 
    * Currently configuration is provided for:
      * [Eclipse Luna 4.4](https://github.com/QualInsight/qualinsight-contribution-guidelines/tree/master/eclipse/4.4-luna)
      * [Eclipse Mars 4.5](https://github.com/QualInsight/qualinsight-contribution-guidelines/tree/master/eclipse/4.5-mars)
    * This includes configuration for:
      * java ``import`` order
      * java code formatting (style)
      * java code cleanup (save actions)
2. if no configuration is provided for your preferred IDE, please contact us, we'll be happy to help you configure it correctly
3. classes must respect the "single responsibility principle" (SRP)
4. methods must be concise, i.e. method complexity should not be greater that 10
5. class names and method names must be clear and informative
6. use SonarLint frequently (see below)
7. if you need to add a third party library, please first discuss with us in order to make sure that we agree on the library and on the version to be used.
8. if you need to change a library version, please first discuss with us in order to make sure that we won't introduce compatibility issues

### Why do I have to use SonarLint ?

When submitting a PR, the PR triggers a Travis build which triggers in turn a ``sonarqube.com`` analysis. We do our best in order to have our projects pass SonarQube's quality gate and ask contributors to do the same and participate in this effort. The easiest way to do this is to install SonarLint plugin then use it with a default and up-to-date configuration in order to make sure that their contribution does not introduce quality issues.

Using SonarLint is not mandatory as long as:

* contributed code does not introduce new blocker issues
* contributed code does not indroduce new critical issues

Non comlpliant PRs won't be merged until detected issues are fixed.

[SonarLint](http://www.sonarlint.org) can be downloaded from the official website.