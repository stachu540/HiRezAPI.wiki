## Request API access
To access the APIs you'll need your own set of credentials which consist of a Developer ID (devId) and an Authentication Key (authKey). To getting those credentials, you need filling form on this link: https://fs12.formsite.com/HiRez/form48/secure_index.html

## Sample supported builds

### Maven
Add to `pom.xml` build.
```xml
<repositories>
    ...
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
...
<dependencies>
    ...
    <dependency>
          <groupId>com.github.stachu540</groupId>
          <artifactId>HiRezAPI</artifactId>
          <version>2.0</version>
     </dependency>
</dependencies>
...
```
### Gradle
Add to `build.gradle` build.
```groovy
...
repositories {
  ...
  maven {
    url  "https://jitpack.io"
  }
}
...
dependencies {
  ...
  compile "com.github.stachu540:HiRezAPI:2.0"
}
...
```

For starting using script check [Wiki page](./Example-Usage).