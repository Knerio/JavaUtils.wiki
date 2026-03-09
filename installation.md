You can just add the repository/dependecy for gradle or maven to your project

# Gradle

Repository (gradle): - Not maintained anymore
```
repositories {
  maven("https://repo.derioo.de/releases")
}
```

Dependency (gradle): - Not maintained anymore
```
dependencies {
  implementation("de.derioo.javautils:[subproject]:2.7.0")
}
```
Available subprojects:
- common
- paper
- discord

# Maven

Repository (maven): - Not maintained anymore
```
<repositories>
  <repository>
    <id>derio-releases</id>
    <name>Derios Repository</name>
    <url>https://repo.derioo.de/releases</url>   
  </repository>
</repositories>
```

Dependency (maven): - Not maintained anymore
```
<dependencies>
  <dependency>
    <groupId>de.derioo.javautils</groupId>
    <artifactId>[subproject]</artifactId>
    <version>2.1.1</version>
    </dependency>
</dependencies>
```

Available subprojects: - Not maintained anymore
- common
- paper
- discord
