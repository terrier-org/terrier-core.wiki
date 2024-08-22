Testing

1. Check that changes work with older PyTerrier versions.


This document describes the steps to creating a release.

1. Update doc/whats_new.md and set the date

2. Bump copyright year in source code if necessary

```bash
#update 2018 as appropriate.
find modules/ src -type f | grep "\.java$" | xargs perl -pi -e 's/The Original Code is Copyright \(C\) (\d+)-\d+/The Original Code is Copyright \(C\) $1-2018/'
```

2.
Set year in pom.xml

3. 

```bash
#set the version number
mvn versions:set -DnewVersion=5.0
mvn versions:commit

#this means that the parent references get updated too
mvn -N versions:update-child-modules

#bump year in pom.xml if appropriate

mvn clean

#prepare the tarballs
mvn -U -Dmaven.javadoc.skip=false -P prepare-release package

# upload to crete
scp modules/assemblies/target/terrier-project-5.7-*.{tar.gz,zip} sibu:/local/www.res/projects/terrier/download/files/

#on Mac
export GPG_TTY=$(tty)

#deploy the jar files
mvn clean
#errors about logging and classifiers means you are running package twice.
mvn -Dgpg.skip=false -Dmaven.javadoc.skip=false -P release -U -DskipTests deploy 
```

4. 
next head to https://oss.sonatype.org/#stagingRepositories

Check that you can see the relevant jar files with the correct version number. If not Drop
If all looks good click Close.

You can follow progress using the Activity tab at the bottom. It takes about 3 minute to validate typically.

if all proceeds OK, press Release.

5. 
Watch for sync to
https://repo1.maven.org/maven2/org/terrier/terrier-core/

6. Tag the release on Github