# dependencies

The application is developed with eclipse http://eclipse.org/downloads/ currently in version 4.3 kepler, I recommend the [Eclipse Modeling Tools](http://eclipse.org/downloads/packages/eclipse-modeling-tools/keplersr1) as it contains most stuff needed. 

List of dependencies :
* 

Check out the code with git, simplest to do so is with the eGit plugin in eclipse.

In build/targetplatform/ you will find the targetplatform for development.

## building

The shr5 application is a eclipse product export, I use buckmister in combination with jenkins to create these platform dependent product exports.

The jenkins jobs can be found at  build/jenkins , there are the job, one to create the target platform(_emf-client-platform-git.xml_), one to execute the tests(_shr5-4.3-tests-git.xml_) and one building the product(_shr5-4.3-git.xml_).

You import the job via jenkins console.