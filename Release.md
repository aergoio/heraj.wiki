# Release process

## Main (from develop branch)

1. Make release/vx.x.x branch and checkout to it
2. Fix protobuf x.x version by tag
3. Test api with aergo chain x.x version by integration test
    1. If found bug, bugfix commit to release/vx.x.x branch; goto 4
    2. If no bug founded, goto 5
4. Update examples (make sure all the examples work), README.md files, annotations
5. Update version to x.x.x in gradle.properties, README and commit it (including 5)
6. Pin tag vx.x.x & push it
7. Upload to bintray central
```sh
# make sure bintray info(systemProp.bintrayUser, systemProp.bintrayKey) 
# is ready on ~/.gradle/gradle.properties
# after deploy it, login to bintray and click publish button 
> ./build.sh deploy
```
8. Write release notes and upload heraj-x.x.x.zip, heraj-x.x.x.tar.gz files
```sh
# Making heraj-x.x.x.zip and heraj-x.x.x.tar.gz files
> ./build.sh pack
> cd ./pack
```
9. Update [Javadoc](https://aergoio.github.io/heraj/javadoc/index.html)
```sh
> ./build.sh docs
> cd ./build/heraj-doc
> git add . && git commit
```
10. Update wiki (api changes, example link)
11. Merge release/vx.x.x branch to master, develop
12. Checkout to develop and remove release/vx.x.x branch
13. Update version to y.y.y-SNAPSHOT and commit it

## Hotfix

1. Checkout to master branch
2. Make hotfix/vx.x.x branch and checkout to it
3. Fix hotfix
4. Fix protobuf x.x version by tag
5. Test api with aergo chain x.x version by integration test
    1. If found bug, bugfix commit to release/vx.x.x branch; goto 4
    2. If no bug founded, goto 5
5. Update examples (make sure all the examples work), README.md files, annotations
6. Update version to x.x.x in gradle.properties, README.md and commit it (including 5)
7. Pin tag vx.x.x & push it
8. Upload to bintray central
```sh
# make sure bintray info(systemProp.bintrayUser, systemProp.bintrayKey) 
# is ready on ~/.gradle/gradle.properties
# after deploy it, login to bintray and click publish button 
> ./build.sh deploy
```
9. Write release notes and upload heraj-x.x.x.zip, heraj-x.x.x.tar.gz files
```sh
# Making heraj-x.x.x.zip and heraj-x.x.x.tar.gz files
> ./build.sh pack
> cd ./pack
```
10. Update [Javadoc](https://aergoio.github.io/heraj/javadoc/index.html)
```sh
> ./build.sh docs
> cd ./build/heraj-doc
> git add . && git commit
```
11. Update wiki (api changes, example link)
12. Merge hotfix/vx.x.x branch to master
13. Merge hotfix/vx.x.x branch to develop while keeping SNAPSHOT version in develop
14. Checkout to develop and remove hotfix/vx.x.x branch


## Releases

see [release page](https://github.com/aergoio/heraj/releases)