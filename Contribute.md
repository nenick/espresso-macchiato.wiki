Contribution is always welcome!

# Wiki Contribution

* [Template Element Page](Template Element Page)

# Code contribution

## Test before you push

Always write some tests to prove the functionality and stability for new elements and tools.
Run basic tests to have a high chance that automatic build and test will not fail.

    ./test-roject.sh

## Workflow with submodule

> Intended for collaborators which has write permission but does also work if you use a fork.

Submodule gives the possibility to always change/extend this library without waiting for new releases. Alternative you can create snapshots for your own, but this would mean always to change and build your snapshot before you can use the changes in your current project.

### Setup

On command line switch into your project folder and add your specific espresso-macchiato team branch as submodule 

    git submodule add -b collaborator/my-team git://github.com/nenick/espresso-macchiato.git

Include espresso-macchiato modules in your settings.gradle

    include ':espresso-macchiato'
    project(':espresso-macchiato').projectDir = new File(rootDir, "espresso-macchiato/espresso-macchiato")
    include ':uiautomator-noop'
    project(':uiautomator-noop').projectDir = new File(rootDir, "espresso-macchiato/uiautomator-noop")

In your modules change espresso-macchiato dependency to new submodule

    androidTestCompile project(':espresso-macchiato')

Now the espresso-machiato is ready to enjoy.

### Register VCS root

In Settings > Version Control add the espresso-macchiato root.

### Init/Update submodule

    git submodule update --init --recursive

### Push back changes

(todo)

### Sync with master branch

(todo)

# Create release

Finish RELEASE_NOTES.md and run following command from your PC (change version!):

    ./gradlew :espresso-macchiato:release -Prelease.version=1.2.0

This command will do and trigger:

1. do: check current git status for not synchronized changes
2. do: create new release tag with given release.version
3. do: push release tag to github
4. trigger: circle ci to build and test the release tag
5. trigger: circle ci to push the release artifacts to github
6. trigger: circle ci to push the release artifacts to bintray

When last trigger was successful the release is ready to use. 

As last step update the version number at:

* [Wiki Sidebar](https://github.com/nenick/espresso-macchiato/wiki/_Sidebar_MainPages/_edit)
* [Get Started](https://github.com/nenick/espresso-macchiato/wiki/Get-Started/_edit)