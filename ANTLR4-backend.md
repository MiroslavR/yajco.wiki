# Introduction
This page is a system guide for the ANTLR4 backend. ANTLR4 is an _ALL(*)_ parser generator. You can read more about it on [its official website](https://www.antlr.org/).

The backend resides in the `yajco-antlr4-parser-generator-module` project and `yajco.generator.parsergen.antlr4` package. To use it, add the following dependencies to your language project (replace version):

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
* Package `translator`:
  * `ModelTranslator`: The grammar generator. Generates an ANTLR4 grammar model based on the language model, parser class name and parser package name. The algorithm is described in the section [Grammar generation](#grammar-generation).
  * `LabelProvider`: Provides unique labels to elements within alternatives in generated grammars for distinction in semantic actions.
* Package `model`: Abstract representation of the ANTLR4 grammar.
  * `Element`: Interface for model elements. The `String generate()` method generates a textual representation of the element.
  * `Grammar`: Root element. Contains grammar name, parser class header (used to specify the package), list of parser rules, and list of implicit tokens (those without a matching lexer rule; used for implementing custom lexers).
  * `ParserRule`: Represents a parser rule. Contains the rule name (symbol), `returns [...]` construct for declaration of return value of the rule's context object, and rule body (`Part`).
  * `Part`: Part of a rule's RHS. Contains semantic actions before and after the part, associativity specification (unspecified, left or right), part label (for referencing in semantic actions), and a parent part. There are several kinds of parts:
    * `RulePart`: Represents a reference to a rule. Contains the rule symbol.
    * `ZeroOrOnePart`: Represents a subrule for matching an inner part 0 or 1 times, e.g. `(x)?`.
    * `ZeroOrMorePart`: Ditto for 0 or more times, e.g. `(x)*`.
    * `OneOrMorePart`: Ditto for 1 or more times, e.g. `(x)+`.
    * `CompositePart`: Abstract part consisting of multiple parts.
      * `AlternativePart`: Represents a list of alternatives, e.g. `x | y | z`.
      * `SequencePart`: Represents a sequence of parts, e.g. `x y z`.

# Template overview

This sections describes the Apache Velocity templates used for class generation.

## `Parser.javavm`
Template for the parser wrapper, which provides ANTLR-independent interface and completes reference resolution after the ANTLR-generated parser is done parsing.

Parameters:
  * `ANTLRParserFullClassName`: Full class name of ANTLR-generated parser.
  * `ANTLRLexerFullClassName`: Full class name of the lexer that the ANTLR-generated parser will use.
  * `parserPackageName`: Package name of the parser wrapper.
  * `parserClassName`: Simple class name of the parser wrapper.
  * `mainElementClassName`: Class name of the main element of the user domain model.
  * `returnVarName`: Name of the return value variable tied to context objects used to map the parser tree to the object model.

## `ParserException.javavm`
Template for the parser exception class.

Parameters:
  * `parserPackageName`: Package name where the parser wrapper resides.

## `Lexer.javavm`

Template for the lexer class, which is concerned with:
  1. Instantiating the YAJCo lexer with language-dependent token types and skips.
  2. Adaptation between the ANTLR4 and YAJCo lexer interfaces.

Parameters:
  * `lexerPackageName`: Package name of the lexer class.
  * `lexerClassName`: Class name of the lexer.
  * `tokens`: `Map<String, String>` mapping token type names to regular expressions.
  * `skips`: `List<SkipDef>` specifying patterns to skip.
  * `firstUserTokenType`: The number assigned to the first token type in ANTLR-generated parsers; `org.antlr.v4.runtime.Token.MIN_USER_TOKEN_TYPE` by default.
  * `Utilities`: `yajco.generator.util.Utilities` class.

# Grammar generation
The grammar generation consists of two phases:
1. Generating rules for concepts that are roots in the inheritance hierarchy. Notations of the subconcepts are merged into the RHS of the root concept rules to avoid indirect left recursion with operators.
2. Generating rules for concepts that are _not_ roots in the inheritance hierarchy and do not have their own rule due to the merging mentioned above, but require that rule due to being in a composition relationship with some other concept.

The context class of each rule is extended with a custom field for the return value of the rule, named `_retval`. The type of `_retval` varies depending on which object model element the rule is associated with.  That is used to map the parse tree to the object model. The semantic actions embedded in the generated grammar build this object model.

## Algorithm 1: Processing root concepts

The algorithm begins with iterating over the root concepts in the inheritance hierarchy - those that do not have a parent. For each root concept, a rule is created and every concrete concept that is a direct or indirect child of it is translated into a list of alternatives according to [algorithm 2](#algorithm-2-translating-a-concrete-concept-to-a-list-of-alternatives). These lists of alternatives are then joined together into a single list of alternatives.

Once a root concept is translated into a list of alternatives, it still requires further processing:
1. Creating a parentheses alternative, if required.
2. Resolving operator precedence.

If the root concept is annotated with `@Parentheses`, an alternative in the form of `LPAR nonterminal RPAR` is prepended to the list of alternatives. The nonterminal symbol refers to the root concept rule itself. `LPAR` and `RPAR` refer to the tokens of the left and right parenthesis, respectively. The semantic action for this alternative assigns the return value of the `nonterminal` node to the return value of the root concept rule. Here is an example of a parentheses alternative in an expression language:

```antlr
T_LPAR nt_expression T_RPAR
{
  $_retval = $nt_expression._retval;
}
```

Next, the precedence of operator alternatives must be resolved. They are sorted by precedence (as provided by the `@Operator` annotation) because that is how precedence is expressed in ANTLR4 grammars. Associativity, on the other hand, is expressed directly by marking an alternative. Alternatives with the same precedence are joined together with a subalternative in the place of the token they differ in. The semantic action checks the token type and executes the semantic action of one of the original alternatives. For example, alternatives `expr PLUS expr { [ACTION1] }` and `expr PLUS expr { [ACTION2] }` would be joined together like so:

```antlr
expr op=(PLUS | MINUS) expr
{
    switch ($ctx.op.getType()) {
    case PLUS:
        [ACTION1]
        break;
    case MINUS:
        [ACTION2]
        break;
    }
}
```
When all root concepts rules are generated, the following problem needs to be addressed: concept A _inherits_ from abstract concept B and another concept C _has_ concept A. Since the RHS of the rule A was merged into the rule B, a new rule for the concept A must be created. This is solved as follows:

1. Find out constructor parameters with a reference type or a list/set/array type with an inner reference type.
2. If that reference type associates with a concept without a rule, create a rule for it according to the algorithm for processing root concepts.

Lastly, a new _main_ rule is a created that wraps the starting rule:
```antlr
main returns [StartingConcept _retval] :
  startingRule EOF {
    $_retval = $startingRule.ctx._retval;
  };
```
It features a special `EOF` token at the end which forces the entire input sentence to be taken into account instead of possibly just a part of it. In other words, it disallows "garbage" after the text matching the starting rule. 

## Algorithm 2: Translating a concrete concept to a list of alternatives