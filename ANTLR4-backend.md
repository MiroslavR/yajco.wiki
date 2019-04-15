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

## `Parser.java.vm`
Template for the parser wrapper, which provides ANTLR-independent interface and completes reference resolution after the ANTLR-generated parser is done parsing.

Parameters:
  * `ANTLRParserFullClassName`: Full class name of ANTLR-generated parser.
  * `ANTLRLexerFullClassName`: Full class name of the lexer that the ANTLR-generated parser will use.
  * `parserPackageName`: Package name of the parser wrapper.
  * `parserClassName`: Simple class name of the parser wrapper.
  * `mainElementClassName`: Class name of the main element of the user domain model.
  * `returnVarName`: Name of the return value variable tied to context objects used to map the parser tree to the object model.

## `ParserException.java.vm`
Template for the parser exception class.

Parameters:
  * `parserPackageName`: Package name where the parser wrapper resides.

## `Lexer.java.vm`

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

## Algorithm 1: Processing top-level concepts

Implementated in methods `Grammar translate()` and `void processTopLevelConcept(Concept concept)` of `ModelTranslator`.

The algorithm begins with iterating over the top-level concepts in the inheritance hierarchy - those that do not have a parent. For each top-level concept, a rule is created and every concrete concept that is a direct or indirect child of it is translated into a list of alternatives according to [algorithm 2](#algorithm-2-translating-a-concrete-concept-to-a-list-of-alternatives). These lists of alternatives are then joined together into a single list of alternatives.

Once a top-level concept is translated into a list of alternatives, it still requires further processing:
1. Creating a parentheses alternative, if required.
2. Resolving operator precedence.

If the top-level concept is annotated with `@Parentheses`, an alternative in the form of `LPAR nonterminal RPAR` is prepended to the list of alternatives. The nonterminal symbol refers to the top-level concept rule itself. `LPAR` and `RPAR` refer to the tokens of the left and right parenthesis, respectively. The semantic action for this alternative assigns the return value of the `nonterminal` node to the return value of the top-level concept rule. Here is an example of a parentheses alternative in an expression language:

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
See method `Alternative mergeOperatorAlternatives(List<Alternative> alts)` for implementation details.

When all top-level concepts rules are generated, the following problem needs to be addressed: concept A _inherits_ from abstract concept B and another concept C _has_ concept A. Since the RHS of the rule A was merged into the rule B, a new rule for the concept A must be created. This is solved as follows:

1. Find out constructor parameters with a reference type or a list/set/array type with an inner reference type.
2. If that reference type associates with a concept without a rule, create a rule for it according to the algorithm for processing top-level concepts.

Lastly, a new _main_ rule is a created that wraps the starting rule:
```antlr
main returns [StartingConcept _retval] :
  startingRule EOF {
    $_retval = $startingRule.ctx._retval;
  };
```
It features a special `EOF` token at the end which forces the entire input sentence to be taken into account instead of possibly just a part of it. In other words, it disallows "garbage" after the text matching the starting rule. 

## Algorithm 2: Translating a concrete concept to a list of alternatives

Implemented in method `List<Alternative> processConcreteConcept(Concept concept)` of `ModelTranslator`.

This algorithm takes a concrete concept as input and produces a list of alternatives as output. The notations (constructors or factory methods) of the concept are iterated over. Each notation represents a single alternative in the output list.

The rest of this section details how a notation is translated to an alternative. When translating a notation, we start with two temporary data structures:

* an empty alternative (sequence of grammar elements),
* an empty list of arguments (Java expressions), that will be used to construct the final semantic action for the alternative.

Next, the notation's parts are iterated over. A notation part can either represent a constructor parameter, or a keyword originating from the annotations `@Before` and `@After`. The keyword parts are in expected order unlike the annotations, e.g. `@After("TOKEN") Type param` produces the keyword part after the constructor parameter part.

If a _keyword part_ is found, a terminal/token symbol is added to the alternative. Nothing is added to the argument list because that part does not contribute to abstract syntax.

If a _constructor parameter_ part is found, a terminal or nonterminal symbol is added to the alternative depending on the parameter's type.

Firstly, if the parameter part's type is _primitive_ or `String`, it is going to be a terminal symbol. If the parameter is annotated with `@Token`, the symbol is taken from the annotation; otherwise, the symbol is deduced from the parameter name. An expression for getting the text of the token is added to the argument list: `$ctx.TOKEN.getText()`. If the type is `String`, the token text is taken as is; otherwise it goes through conversion to string, e.g. `Integer.parseInt(...)` for `int`.

Secondly, if the parameter part's type is a _reference type_ (concept class type), a nonterminal symbol for the concept is added to the alternative. An expression for getting the return value of the concept rule is added to the argument list: `$ctx.conceptRule._retval`. To reiterate, the field `_retval` is used to map the parse tree to the object model.

Finally, if the parameter part's type is a _collection/array type_, a new rule is created and its symbol appended to the alternative. An expression for getting the return value of the new rule is added to the argument list: `$ctx.newRule._retval`. The RHS of this new rule depends on the parameter annotations `@Range` and `@Separator`. For example, for a range of [0, inf) and separator token `SEP`, the RHS would be:

```antlr
(innerRule (SEP innerRule)* )?
```

See method `SequencePart generateListGrammar(String elemRule, Range range, String sepToken)` for all possible cases.

If the inner type is a reference type, `innerRule` refers to a concept rule; otherwise it refers to a token. At this time the inner type may not be another collection/array type. The semantic action of the new rule asks ANTLR4 for a list of nodes associated with the symbol `innerRule` via the expression `$ctx.innerRule()` and converts it to a list, set or array of concepts or primitives/strings depending on the exact parameter type. For example, for an array of `Concept` objects the action may look like this:

```java
$_retval = $ctx.concept()
    .stream()
    .map(elem -> elem._retval)
    .toArray(Concept::new);
```

At this point all the notation parts are processed and the alternative and the argument list are filled. For making the final semantic action of the alternative, the expressions in the argument list are joined together in a constructor or factory method call. The object model element produced by the constructor is registered in the reference resolver and assigned as the return value of the concept rule. The action may look like this:

```java
// For a constructor
$_retval = yajco.ReferenceResolver.getInstance().register(
    new Concept(arg1, arg2, ...), arg1, arg2, ...);

// For a factory method
$_retval = yajco.ReferenceResolver.getInstance().register(
    new Concept.factoryMethod(arg1, arg2, ...), arg1, arg2, ...);
```
One special case are enum concepts, which are defined by an enum class. All notations of these concepts contain exactly one keyword part pertaining to one of the enum constants. The generated RHS of an enum concept rule looks like this:

```antlr
CONSTANT1 { $_retval = EnumClass.CONSTANT1; }
    |
CONSTANT2 { $_retval = EnumClass.CONSTANT2; }
   ...
```