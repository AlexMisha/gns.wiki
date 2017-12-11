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
Eeach interface have to be documented and each method of each interface have to be documented like follows:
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

gns - main module.
![Project structure](https://drive.google.com/open?id=13DlDfSXkEAjXcY2nW-mkrj75JXOVB7R2)

# General architecture

# Database

# Communicating with git services

# Notification

# User Interface