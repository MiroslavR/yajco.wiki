# Introduction
This page is a system guide for the ANTLR4 backend. ANTLR4 is an _ALL(*)_ parser generator. You can read more about it on [its official website](https://www.antlr.org/).

The backend resides in the `yajco-antlr4-parser-generator-module` project and `yajco.generator.parsergen.antlr4` package. To use it, add the following dependencies to your language project:

```xml
<dependencies>
    <dependency>
        <groupId>sk.tuke.yajco</groupId>
        <artifactId>yajco-annotation-processor</artifactId>
        <version>[YAJCO_VERSION]</version>
    </dependency>
    <dependency>
        <groupId>sk.tuke.yajco</groupId>
        <artifactId>yajco-antlr4-parser-generator-module</artifactId>
        <version>[YAJCO_VERSION]</version>
    </dependency>
</dependencies>
```

# Class overview

The backend consists of the following classes:
* `Antlr4CompilerGenerator`: The entry point of the module. 