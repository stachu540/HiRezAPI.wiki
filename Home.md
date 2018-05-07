# Getting Started
## Import Dependency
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
          <artifactId>HiRezAPI-core</artifactId> 
          <!--for paladins-->
          <!--<artifactId>HiRezAPI-paladins</artifactId>-->
          <!--for smite-->
          <!--<artifactId>HiRezAPI-smite</artifactId>-->
          <version>2.1.0</version>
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
  compile "com.github.stachu540:HiRezAPI-core:2.1.0"
    // for paladins
//  compile "com.github.stachu540:HiRezAPI-paladins:2.1.0"
    // for smite
//  compile "com.github.stachu540:HiRezAPI-smite:2.1.0"
}
```
## Usage
### Core `HiRezAPI-core`
Example below shows initialize API for Smite PC
```java
SmiteGame smite = API.smite(Smite.PC).init("<dev-id>", "<auth-key>");
```
Another example below shows initialize API for Paladins XBOX
```java
PaladinsGame smite = API.paladins(Paladins.XBOX).init("<dev-id>", "<auth-key>");
```
### Smite `HiRezAPI-smite`
Example below shows initialize API for Smite PC
```java
SmiteGame smite = SmiteAPI.of(Smite.PC).init("<dev-id>", "<auth-key>");
```
### Paladins `HiRezAPI-paladins`
Example below shows initialize API for Paladins XBOX
```java
PaladinsGame smite = PaladinsAPI.of(Paladins.XBOX).init("<dev-id>", "<auth-key>");
```
It is up to you which Classes are you using