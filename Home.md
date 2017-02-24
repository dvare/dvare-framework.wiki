##Table of Contents


   * [Introduction](#Introduction)
   * [Installation](#Installation)
      * [Dependency](#Dependency)
      * [Configuration](#Configuration)

##Introduction

The dvare-framework is a model-based java expression language designed to describe business logic in [Dvare Rule Engine](#). The dvare-framework contains set of predefined which helps non-technical background peoples to describe business logic in the real domain.

##Installation

###Dependency
The artifact dvare-framework is published is central repository. In order to use snapshot versions, you need to add the following maven repository in your `pom.xml`:

```xml
<repository>
    <id>ossrh</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
</repository>
```


 Maven dependency:
```xml
<dependencies>
        <dependency>
            <groupId>org.dvare</groupId>
            <artifactId>dvare-framework</artifactId>
            <version>1.4</version>
        </dependency>         
</depend