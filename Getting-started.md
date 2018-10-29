### Download

#### Maven
```sh
<repositories>
  <repository>
    <id>jcenter</id>
    <url>https://jcenter.bintray.com</url>
  </repository>
</repositories>

...

<dependencies>
  <dependency>
    <groupId>io.aergo</groupId>
    <artifactId>heraj-transport</artifactId>
    <version>${RECENT_VERSION}</version>
  </dependency>
</dependencies>
```

#### Gradle
```sh
repositories {
  jcenter()
}

...

dependencies {
  implementation 'io.aergo:heraj-transport:${RECENT_VERSION}'
}
```

* [Create an account](https://github.com/aergoio/heraj/wiki/Create-an-account)
* [Commit transaction](https://github.com/aergoio/heraj/wiki/Commit-transaction)
* [Smart contract](https://github.com/aergoio/heraj/wiki/Smart-contract)
  * [Deploy](https://github.com/aergoio/heraj/wiki/Smart-contract-deploy)
  * [Execute](https://github.com/aergoio/heraj/wiki/Smart-contract-execute)
  * [Query](https://github.com/aergoio/heraj/wiki/Smart-contract-query)