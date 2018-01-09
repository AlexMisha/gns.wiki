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

### Project organization

**gns** - main module.
[[/images/project-structure/packages.png]]

### Branches organization

**master** - stable branch production <br />
**testing** - branch for merge with master after testing unstable branch <br />
**bug/issue{ticket num}** - fixing bug branch <br />
**task/issue{ticket num}** - developing specified task <br />
**release-{release version}** - release branch

### Merge rules

**bug|task/issue{ticket num}** -> **bug|task/issue{parent ticket num}** <br />
**bug|task/issue{parent ticket num}** -> **testing** <br />
**testing** -> **master** <br />
**master** -> **release**

### Commit signature

bug|task{ticket num}: {description or link to comment in ticket}

# General architecture

[[/images/project-structure/gnsGeneral.png]]

# Database

General database schema

[[/images/project-structure/Database.png]]

Each entity and repository have to be covered by unit-tests

## DAO

For DAO logic developer should use [Repository pattern](https://msdn.microsoft.com/en-us/library/ff649690.aspx) <br />
ORM-framework for working with [SQLite](https://www.sqlite.org/) - [Room](https://developer.android.com/topic/libraries/architecture/room.html) <br />

Minimal interface for each repository should extend follows interface: <br /> <br />
[[/images/project-structure/CRUDRepository.png]]

Use [Dagger 2](https://github.com/google/dagger) for repository injection

# Authentication

# Communicating with git services

Three interfaces without any concretization:
* ProjectApi
* BranchApi
* CommitApi

Api of concrete git services have to extend those interfaces.

**Naming rule**:
```
<GitServiceName><Entity>Api
Example: GitHubProjectApi
```

Dagger for dependency injection.


# Notification

# User Interface