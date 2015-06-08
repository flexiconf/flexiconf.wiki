Flexiconf is designed to be used with JVM projects. While it is primarily written in Scala, we provide a Java-friendly API that can be easily consumed in any JVM language.

### Scala

Only 2.10.x and 2.11.x are currently supported.

**Installing with sbt**

Add the following to your project's `build.sbt`:

```scala
libraryDependencies += "se.blea.flexiconf" %% "flexiconf-core" % "0.0.1"
```

**Basic usage**

```scala
import se.blea.flexiconf.Parser

val configPath = "/path/to/config.conf"
val schemaPath = "/path/to/schema.conf"

Parser.parseConfig(configPath, schemaPath) map { 
  config =>

    // Use \ to return the first directive named "serverName"
    val serverName = config \ "serverName"
    
    // Use % to pluck arguments named "port" and "address" 
    // from the "listen" directive
    val (port, address) = config \ "listen" % ("port", "address")

    // Use \\ to return all directives matching the name "user"
    val allUsers = (config \\ "user") map { 
      user =>
      
        // Use \ to return the first directives named "name", 
        // "email", and "homepage"
        val (name, email, url) = user \ ("name", "email", "homepage")

        // Use ? to return true if the "admin" directive exists 
        // for this user
        val isAdmin = user ? "admin"
      
        // Use Directives or ArgumentValues in place of Strings, 
        // Ints, Floats, Doubles, and Booleans
        User(name, email, new URL(url), isAdmin)
    }

    // Use | to allow default values if a Directive or 
    // ArgumentValue doesn't exist
    val actualAddress = address | "127.0.0.1"
    val actualPort = port | 8080

    new Config(serverName, actualAddress, actualPort, allUsers)
}
```

### Java

**Installing with Maven**

Add the following to your project's `pom.xml`:

```xml
<dependency>
  <groupId>se.blea.flexiconf</groupId>
  <artifactId>flexiconf-core_2.11</artifactId>
  <version>0.0.1</version>
</dependency
```

**Basic usage**

```java
TBD
```
