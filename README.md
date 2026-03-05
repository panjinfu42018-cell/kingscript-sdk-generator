# kingscript-sdk-generator

KingScript SDK Generator 是一个基于 Spring Boot 的 SDK 生成器项目。

## 项目信息

- **GroupId**: com.kingdee
- **ArtifactId**: kingscript-sdk-generator
- **Package**: kd.kingscript.sdk.generator
- **Java Version**: 17
- **Spring Boot Version**: 3.2.0

## 快速开始

### 环境要求

- JDK 17+
- Maven 3.6+

### 运行项目

```bash
mvn spring-boot:run
```

### 打包

```bash
mvn clean package
```

## 项目结构

```
kingscript-sdk-generator
├── src
│   ├── main
│   │   ├── java
│   │   │   └── kd/kingscript/sdk/generator
│   │   │       └── KingscriptSdkGeneratorApplication.java
│   │   └── resources
│   │       └── application.yml
│   └── test
│       └── java
│           └── kd/kingscript/sdk/generator
│               └── KingscriptSdkGeneratorApplicationTests.java
└── pom.xml
```
