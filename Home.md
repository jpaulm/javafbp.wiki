John Cowan built the first Java implementation of the FBP concepts, which was also the first implementation to use native threads, allowing it to take advantage of all the processors on the computer. This software, which has been undergoing continuous refinement and improvement during the years since, now called JavaFBP, is available as Open Source on GitHub. An older version is still on SourceForge, but is not being maintained.

Material on the syntax of JavaFBP component and network definitions and the component API can be found at http://www.jpaulmorrison.com/fbp/jsyntax.htm ("JavaFBP Syntax and Component API").

In earlier JavaFBP versions, the scheduler presented an IIP to a component _once per invocation_. This has been changed as of JavaFBP-2.6 to _once per activation_.  In practice this will only affect "non-loopers" (components that get reactivated multiple times).  

Checking has been added (Aug., 2014) to make sure that all input connections have been provided. Since this was not being checked before, some users may have components that treat some input ports as optional. To make this explicit, a new `optional` parameter has been added to the `InPort` metadata. If this causes any problems for current users, please let us know.

Gradle (http://www.gradle.org/ ) is now being used for packaging. To build the project, make sure Gradle is installed, and then follow the instructions in the `README` file for this project. 
