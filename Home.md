This is a pilot project of hpcviewer based on Eclipse 4, rewriting mostly from scratch. Some parts are portable without modification (like **hpcdata** plugin), many are heavily modified.
Once stable, we may integrate into HPCToolkit spack build system.

# Goals
* Work the latest version of Eclipse and newer version of Java (11 or newer).
  * Doesn't work with Eclipse 4.18 (2020.12) due to crash on ppc64le. 
  * Eclipse prior 4.18 doesn't work well with Java 15.
* Work with 4 platforms: Win32, Mac, Linux x86_64 and Linux ppcle64. 
  * Built with with Eclipse 4.18 works well on Arm (aarch64). Need further tests.
* Built with a command line (Maven) from Linux, Mac and Windows.
* Integrate smoothly between `hpcviewer` and `hpctraceviewer.
* Can be automatically tested.
  * Candidate platform: [RCPTT](https://www.eclipse.org/rcptt/) and [SWTBot](https://www.eclipse.org/swtbot/)

# Differences with the "classic" hpcviewer

|  | hpcviewer | hpcviewer.e4 |
|--|-----------|--------------|
|Repo.  | https://github.com/hpctoolkit/hpcviewer|https://github.com/hpctoolkit/hpcviewer.e4|
|Eclipse| 3.7 for Linux and Windows, 4.6 + compatibility layer for Mac | 4.16.         |
|Java.  | 7 and 8 for Linux and Windows, 8 for Mac   | 8 or newer (but not Java 15).  |
|GTK.   | 2.x. | 3.20 or newer |
|Platforms supported| 32 and 64 bits, ppc64le, ppc| 64 bits only and ppcle64. Soon Aarch64 |
|Build systems.     | Eclipse IDE. | Maven or Eclipse IDE |
|Applications | hpcviewer & hpctraceviewer | hpcviewer (hpctraceviewer is merged into hpcviewer) |

# Links

* [Java tutorial](http://web.archive.org/web/20190815125800/https://docs.oracle.com/javase/tutorial/) by Oracle
* [Maven in 5 minutes](http://web.archive.org/web/20190815125723/https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) by the Apache Software Foundation
* [Version Control with Git](https://swcarpentry.github.io/git-novice/) - Software Carpentry lesson by Daisie Huang and Ivan Gonzalez1


## Eclipse stuffs
* Eclipse Tycho for building plug-ins, OSGi bundles and Eclipse applications - Tutorial by Lars Vogel and Simon Scholz
* Standard Widget Toolkit (SWT) for developing user interfaces in Eclipse-based applications
* https://www.eclipse.org/swt/faq.php
* [Migrating from Eclipse 3.x to Eclipse 4 (e4)](https://www.eclipse.org/community/eclipse_newsletter/2013/february/article1.php)
* [Migrating Eclipse 3.x plug-ins and RCP applications to Eclipse 4 - Tutoria](https://www.eclipse.org/community/eclipse_newsletter/2013/february/article3.php)
* [Tutorial: How to migrate your Eclipse 3 into a Eclipse 4 application](https://jaxenter.com/eclipse-migration-tutorial-124527.html)

## UI Test tools
* RCP Testing tool https://www.eclipse.org/rcptt/
* UI functional testing tools https://www.eclipse.org/swtbot/

## Deployment
* https://developer.apple.com/library/archive/documentation/Java/Conceptual/Java14Development/03-JavaDeployment/JavaDeployment.html
* http://docs.oracle.com/javase/7/docs/technotes/guides/jweb/packagingAppsForMac.html