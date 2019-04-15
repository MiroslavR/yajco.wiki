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
* `Antlr4CompilerGenerator`: The main class implementing the `CompilerGenerator` interface. It is concerned with:
  1. Invoking the grammar generator and the ANTLR4 tool for generating a parser.
  2. Generating the lexer (lexical analyser), parser wrapper and parse exception classes from templates.
* `translator.ModelTranslator`: The grammar generator. Generates an ANTLR4 grammar model based on the language model, parser class name and parser package name.
* `translator.LabelProvider`: Provides unique labels to elements within alternatives in generated grammars for distinction in semantic actions.
* Package `model`: Abstract representation of the ANTLR4 grammar.