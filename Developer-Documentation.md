# Repository and code conventions

## Code

[General Code Style](https://android.github.io/kotlin-guides/style.html)

Every class have to contain author and since credentials.
```kotlin
/**
 * @author shepard
 * @since 11.12.2017
 */
class SomeClass
```
Eeach interface have to be documented and each method of each interface have to be documented like follows (except inherited interfaces):
```kotlin
/**
 * @author shepard
 * @since 11.12.2017
 *
 * Description
 */
interface SomeInterface {
    /**
     * Description
     * 
     * @param arg description
     * @return description
     */
    fun method(arg: Int): Int
}
```
General rule - writing **testable** code.

## Repository

### Branches organization

`master` - stable branch production <br />
`testing` - branch to merge with master after testing <br />
`bug/issue{ticket num}` - fixing bug branch <br />
`task/issue{ticket num}` - developing specified task <br />
`release-{release version}` - release branch

### Merge rules

`bug|task/issue{ticket num} -> bug|task/issue{parent ticket num}` <br />
`bug|task/issue{parent ticket num} -> testing` <br />
`master -> testing` <br />
`testing -> release-{major}.{minor}.{patch}[-{pre-release}]` <br />
where `pre-release` is: `alpha|beta|rc-{version num}`. Version num format: `##` <br />

### Versioning

Using [semantic versioning](https://semver.org/) <br />

Start version: `0.0.0-alpha01` <br />
Only `major` and `minor` updates affects `versionCode` <br />
Update version occurs in `master branch` only <br />

### Commit signature

`bug|task{ticket num}: {description or link to comment in ticket}`

# General architecture

[[/images/project-structure/Architecture.png]]

# Database

General database schema

[[/images/project-structure/DatabaseSchema.png]]

## DAO

For DAO logic developer should use [Repository pattern](https://msdn.microsoft.com/en-us/library/ff649690.aspx) <br />
ORM-framework for working with [SQLite](https://www.sqlite.org/) - [Room](https://developer.android.com/topic/libraries/architecture/room.html) <br />

# GitApi

# Notification

# User Interface

Screens schema

[[/images/project-structure/Screens.png]]

Use MVVM pattern for ui-development