Contribution is always welcome!

# Wiki Contribution

* [Template Element Page](Template Element Page)

# Code contribution

### Test before you push

Always write some tests to prove the functionality and stability for new elements and tools.
Run basic tests to have a high chance that automatic build and test will not fail.

    ./test-roject.sh

### Workflow with submodule

> Intended for collaborators which has write permission but does also work if you use a fork.

Submodule gives the possibility to always change/extend this library without waiting for new releases. Alternative you can create snapshots for your own, but this would mean always to change and build your snapshot before you can use the changes in your current project.

Add your specific espresso-macchiato team branch as submodule 

    git submodule add -b collaborator/my-team git://github.com/nenick/espresso-macchiato.git

Include espresso-macchiato modules in your settings.xml

    include ':espresso-macchiato'
    project(':espresso-macchiato').projectDir = new File(rootDir, "espresso-macchiato/espresso-macchiato")
    include ':uiautomator-noop'
    project(':uiautomator-noop').projectDir = new File(rootDir, "espresso-macchiato/uiautomator-noop")

In your project change espresso-macchiato dependency to new submodule

    androidTestCompile project(':espresso-macchiato')
