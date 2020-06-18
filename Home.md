# Getting Started
- [Request API access](#Request-API-access)
- [Import Dependency](#Import-Dependency)
- [Usage](#Usage)
- [Custom Session Storage](#Custom-Session-Storage)

## Request API access
To access the APIs you'll need your own set of credentials which consist of a Developer ID (devId) and an Authentication Key (authKey). To getting those credentials, you need filling form on this link: https://fs12.formsite.com/HiRez/form48/secure_index.html

## Import Dependency
- [Maven](#Maven)
- [Gradle](#Gradle)
- [Gradle (Kotlin DSL)](#Gradle-Kotlin-DSL)
### Maven
```xml
<repositories>
    <repository>
        <id>jcenter</id>
        <url>https://jcenter.bintray.com</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
          <groupId>com.github.stachu540</groupId>
          <!--for all games-->
          <artifactId>HiRezAPI-all</artifactId> 
          <!--for paladins-->
          <!--<artifactId>HiRezAPI-paladins</artifactId>-->
          <!--for smite-->
          <!--<artifactId>HiRezAPI-smite</artifactId>-->
          <!--for realm royale-->
          <!--<artifactId>HiRezAPI-realm</artifactId>-->
          <version>${version}</version>
     </dependency>
</dependencies>
```
### Gradle
```groovy
repositories {
  jcenter()
}

dependencies {
// for all games
  compile "com.github.stachu540:HiRezAPI-all:$version"
// for paladins
//  compile "com.github.stachu540:HiRezAPI-paladins:$version"
// for smite
//  compile "com.github.stachu540:HiRezAPI-smite:$version"
// for realm royale
//  compile "com.github.stachu540:HiRezAPI-realm:$version"
}
```

### Gradle (Kotlin DSL)
```kts
repositories {
  jcenter()
}

dependencies {
// for all games
  compile("com.github.stachu540:HiRezAPI-all:$version")
// for paladins
//  compile("com.github.stachu540:HiRezAPI-paladins:$version")
// for smite
//  compile("com.github.stachu540:HiRezAPI-smite:$version")
// for realm royale
//  compile("com.github.stachu540:HiRezAPI-realm:$version")
}
```
## Usage

### Initialize instance
Each classes below have `#create()` method to initialize instance:

* For Smite is `SmiteGame`
* For Paladins is `Paladins`
* For Realm Royale is `RealmRoyale`

Example:
```java
// JAVA
Paladins.create(config -> config
  .setDevId("1004")
  .setAuthKey("23DF3C7E9BD14D84BF892AD206B6755C")
  // setUserAgent("User Agent") - Default is "HiRezAPI <version> [Rev. <commit_hash>]"
  // setSessionStorage(FileSessionStorage("session.txt")) - default is Cached while java process is in active
  // setDefaultLanguage(Language.Polish) - Default is English
)
```
```kotlin
// Kotlin
SmiteGame.create {
  it.devId = "1004"
  it.authKey = "23DF3C7E9BD14D84BF892AD206B6755C"
  // it.userAgent = "User Agent" - Default is "HiRezAPI <version> [Rev. <commit_hash>]"
  // it.setSessionStorage = FileSessionStorage("session.txt") - default is Cached while java process is in active
  // it.defaultLanguage = Language.Polish - Default is English
)
```

# Custom Session Storage
To Create your own Session Storage use `SessionStorage` interface