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
        <id>jitpack</id>
        <url>https://jitpack.io</url>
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
          <version>v3</version>
     </dependency>
</dependencies>
```
### Gradle
```groovy
repositories {
  maven { url "https://jitpack.io" }
}

dependencies {
// for all games
  compile "com.github.stachu540:HiRezAPI-all:v3"
// for paladins
//  compile "com.github.stachu540:HiRezAPI-paladins:v3"
// for smite
//  compile "com.github.stachu540:HiRezAPI-smite:v3"
// for realm royale
//  compile "com.github.stachu540:HiRezAPI-realm:v3"
}
```

### Gradle (Kotlin DSL)
```kts
repositories {
  maven("https://jitpack.io")
}

dependencies {
// for all games
  compile("com.github.stachu540:HiRezAPI-all:v3")
// for paladins
//  compile("com.github.stachu540:HiRezAPI-paladins:v3")
// for smite
//  compile("com.github.stachu540:HiRezAPI-smite:v3")
// for realm royale
//  compile("com.github.stachu540:HiRezAPI-realm:v3")
}
```
## Usage

### Initialize configuration
Using `ConfigBuilder` you will initialize into the `#initConfig(<config>)`

* For Smite is `SmiteGame`
* For Paladins is `Paladins`
* For Realm Royale is `RealmRoyale`

Those classes are have static methods. You don't need initialization into field or variable.

example
```java
RealmRoyale.initConfig(new ConfigurationBuilder()
  .setDevId("1004")
  .setAuthKey("23DF3C7E9BD14D84BF892AD206B6755C")
  // setUserAgent("User Agent") - Default is "HiRezAPI <version> [Rev. <commit_hash>]"
  // setSessionStorage(FileSessionStorage("session.txt")) - default is Cached while java process is in active
  // setEndpoint(Realm) - Default is PC
  // setDefaultLanguage(Language.Polish) - Default is English
)
```

# Custom Session Storage
To Create your own Session Storage use `SessionStorage` interface