# Release process

## Main (from develop branch)

1. Check protobuf version tag to target aergo version (update if necessary)
2. Check annotations
3. `git branch release/vx.x.x && git checkout release/vx.x.x`
4. Change aergo version of test and integration test with it
5. Update version to x.x.x in gradle.properties, README && `git commit -m "Prepare for vx.x.x" && git push origin`
6. If 5 success in travis, `git tag vx.x.x && git push origin vx.x.x`
7. Upload to bintray central
```sh
# make sure bintray info(systemProp.bintrayUser, systemProp.bintrayKey) 
# is ready on ~/.gradle/gradle.properties
# after deploy it, login to bintray and click publish button 
> ./build.sh deploy
```
8. Write release notes and upload heraj-x.x.x.zip, heraj-x.x.x.tar.gz, fat jar files
```sh
# Making heraj-x.x.x.zip and heraj-x.x.x.tar.gz and fat jar files
> ./build.sh pack & ./build.sh fat
```
9. Update [Javadoc](https://aergoio.github.io/heraj/javadoc/index.html)
```sh
> ./build.sh docs
> cd ./build/heraj-doc
> git add . && git commit
```
10. `git checkout develop && git merge release/vx.x.x && git checkout master && git merge release/vx.x.x`
11. Update version to x.x.x-SNAPSHOT in gradle.properties && git commit -m "Start vx.x.x snapshot"

## Releases

see [release page](https://github.com/aergoio/heraj/releases)