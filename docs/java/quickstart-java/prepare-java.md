---
title: Preparation - EC
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
## Environment Requirements

* Operating System Requirements:
  * Windows
  * MacOS
  * Linux
  * Solaris
* Programming Language Version Requirements: Java JDK 1.7 (64-bit) and above.

## Installing Java Development Kit

For best support and to reduce compatibility issues, we recommend installing JDK 1.8+.

Install the latest version of JDK:

1. Visit the Oracle official website download page: [https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/);
2. Note that you need to select the corresponding installation package according to your operating system, download the installation package and install it following the prompts.

## Getting Tiger Open API Java SDK

**Method 1: Using Maven Repository (Recommended)**

We recommend that you obtain the SDK by adding Maven dependencies. Java developers can get the Java SDK through Maven repository. The Maven repository is updated periodically. The current latest version is as follows:

Please add the following code to your pom.xml file:

```xml
<dependency>
  <groupId>io.github.tigerbrokers</groupId>
  <artifactId>openapi-java-sdk</artifactId>
  <version>2.4.3</version>
</dependency>
```

If the SDK cannot be downloaded, please try adding the following repository to your local project's pom.xml file:

```xml
<repositories>
  <repository>
    <id>sonatype-public</id>
    <name>sonatype-public</name>
    <url>https://oss.sonatype.org/content/groups/public/</url>
  </repository>
</repositories>
```

**Method 2: Github/Gitee Code Repository**

The source code of the SDK project is published on both Github and Gitee code repositories.

* Github address: [https://github.com/tigerbrokers/openapi-java-sdk](https://github.com/tigerbrokers/openapi-java-sdk)
* Gitee address: [https:// gitee.com/tigerbrokers/openapi-java-sdk](https://github.com/tigerbrokers/openapi-java-sdk)

You can choose to clone or download the source code from the code repository and manually add dependencies.

## Installing IDE

We recommend using [IntelliJ IDEA](https://www.jetbrains.com/idea/) as your integrated development environment.

For detailed instructions, please refer to the Installing IDE section in the overview.
