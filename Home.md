## Table of Contents


   * [Introduction](#Introduction)
   * [Installation](#Installation)
      * [Dependency](#Dependency)
      * [Configuration](#Configuration)

## Introduction

The dvare-framework is a model-based java expression language designed to describe business logic in [Dvare Rule Engine](#). The dvare-framework contains set of predefined which helps non-technical background peoples to describe business logic in the real domain.

## Installation

### Dependency
The artifact dvare-framework is published is a central repository. In order to use snapshot versions, you need to add the following maven repository in your `pom.xml`:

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
</dependencies>      
```
### Configuration

 Java config:
```java
String functionsPackages=new String[]{"org.dvare.function"};
Boolean silentMode=false;
RuleConfiguration ruleConfiguration= new RuleConfiguration(functionsPackages,silentMode);
```

Spring config:
```xml
<!-- application-context.xml --> 
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns="http://www.springframework.org/schema/beans"
        xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="ruleEngine" class="org.dvare.spring.DvareConfigFactoryBean">
        <property name="functions">
            <list>
                 <value>org.dvare.function</value>
            </list>
        </property>
        <property name="silentMode">false</property>
    </bean>
</beans>
```

```java
ApplicationContext context = new ClassPathXmlApplicationContext("application-context.xml");
RuleConfiguration ruleConfiguration = context.getBean(RuleConfiguration.class);
```