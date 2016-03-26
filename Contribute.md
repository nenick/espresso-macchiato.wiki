Contribution is always welcome!

## Wiki Contribution

* [Template Element Page](Template Element Page)

## Code contribution

### Test before you push

Always write some tests to prove the functionality and stability for new elements and tools.
Run basic tests to have a high chance that automatic build and test will not fail.

    ./test-roject.sh

## Create release

Finish RELEASE_NOTES.md and run following command from your PC (change version!):

    ./gradlew :library:release -Prelease.version=1.2.0

This command will do and trigger:

1. do: check current git status for not synchronized changes
2. do: create new release tag with given release.version
3. do: push release tag to github
4. trigger: circle ci to build and test the release tag
5. trigger: circle ci to push the release artifacts to github
6. trigger: circle ci to push the release artifacts to bintray

When last trigger was successful the release is ready to use. 
As last step update the version at:

* [Wiki Sidebar](https://github.com/nenick/espresso-macchiato/wiki/_Sidebar_MainPages/_edit)
* [Get Started](https://github.com/nenick/espresso-macchiato/wiki/Get-Started/_edit)