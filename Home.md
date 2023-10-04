Welcome to the d1-java wiki!

## Installation (Maven)
```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>co.casterlabs</groupId>
            <artifactId>d1-java</artifactId>
            <version>LATEST_VERSION_OR_COMMITHASH_HERE</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>
```


## Libraries Used

- [Rson](https://github.com/Casterlabs/Rakurai/tree/main/Json) - Our own in-house JSON library.
- [FastLoggingFramework](https://github.com/e3ndr/FastLoggingFramework) - Exactly what it says on the tin.
- [OkHttp](https://square.github.io/okhttp/) - A http Java library.
- [Lombok](https://projectlombok.org) - Useful code generation for Java.
- [IntelliJ Annotations](https://www.jetbrains.com/help/idea/annotating-source-code.html) - Useful code documentation.
- [Cloudflare API](https://developers.cloudflare.com/api/operations/cloudflare-d1-query-database) - Okay this isn't a library, but it's what makes this project possible :^)
