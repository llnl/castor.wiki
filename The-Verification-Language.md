# Grammar

The verification language has the following grammar:

```
<VC> ::= <Invariant> | <Variant> | <Writes> | <Frees>
       | <Requires> | <Ensures> | <Assert> | <Assume>
       | <Lemma> | <Axiom>

<Invariant> ::= "invariant" <Expression>
<Variant>   ::= "variant"   <Expression>
<Requires>  ::= "requires"  <Expression>
<Ensures>   ::= "ensures"   <Expression>
<Assert>    ::= "assert"    <Expression>
<Assume>    ::= "assume"    <Expression>
<Writes>    ::= "no_write" | "writes" <WriteableExpressionList>
<Frees>     ::= "no_free"  | "frees"  <WriteableExpressionList>
<Lemma>     ::= "lemma"     <Identifier> ":" <Expression>
<Axiom>     ::= "axiom"     <Identifier> ":" <Expression>

<Expression> ::= <BinaryOperation> | <FunctionCall> | <WriteableExpression>
               | <UnaryOperation> | "(" <Expression> ")" | <Literal>
               | <Quantifier> | <AddressOf> | <Label>

<BinaryOperation> ::= <Expression> "=>" <Expression>
                    | <Expression> "<->" <Expression>
                    | <Expression> ">=" <Expression>
                    | <Expression> "<=" <Expression>
                    | <Expression> ">>" <Expression>
                    | <Expression> "<<" <Expression>
                    | <Expression> "/\" <Expression>
                    | <Expression> "\/" <Expression>
                    | <Expression> "==" <Expression>
                    | <Expression> "!=" <Expression>
                    | <Expression> "+" <Expression>
                    | <Expression> "-" <Expression>
                    | <Expression> "*" <Expression>
                    | <Expression> "/" <Expression>
                    | <Expression> ">" <Expression>
                    | <Expression> "<" <Expression>
                    | <Expression> "^" <Expression>
                    | <Expression> "|" <Expression>
                    | <Expression> "&" <Expression>

<UnaryOperation> ::= "!" <Expression> | "-" <Expression>

<FunctionCall>   ::= <Identifier> "(" <ExpressionList> ")"
<ExpressionList> ::= <ExpressionList> "," <Expression> | <Expression>

<Quantifier>   ::= <Quant> <VariableList> "." <Expression>
<Quant>        ::= "forall" | "exists"
<VariableList> ::= <VariableList> "," <VariableDecl> | <VariableDecl>
<VariableDecl> ::= <Identifier> ":" <Identifier>

<Literal> ::= <Boolean> | <Number>
<Boolean> ::= "true" | "false"
<Number>  ::= [0-9]+

<Result> ::= "result"

<AddressOf> ::= "&" <WriteableExpression>
<Label>     ::= "@" <Identifier>

<WriteableExpression> ::= <Identifier> | <PointerDereference>
                        | <PostfixExpression> | <Result>
<PointerDereference>  ::= "*" <Atom>
<PostfixExpression>   ::= <PostfixBase> "." <Identifier>
                        | <PostfixBase> "->" <Identifier>
                        | <PostfixBase> "[" <IndexRange> "]"
<PostfixBase>         ::= <PostfixExpression> | <Result>
                        | "(" <Expression> ")" | <Identifier>
<IndexRange>          ::= <Expression> ".." <Expression> | <Expression>

<WriteableExpressionList> ::= <WriteableExpressionList> "," <WriteableExpression>
                            | <WriteableExpression>

<Identifier> ::= [A-Za-z_][A-Za-z0-9_]*
```

## Notes

- The `<Result>` node here is treated as a `<WriteableExpression>`, though this is only the case if the function returns a reference. Otherwise, `<Result>` is treated as an `<Expression>`.
- The `<Number>` node is not an unbounded integer, but a machine integer. The parser first attempts to emit an `int32_t` node. If the number is too large, it then attempts to emit an `int64_t` node. If the number is still too large, it finally attempts to emit a `uint64_t` node before throwing an exception. Because of type promotion in the verification language, it may be desirable to cast integer literals before usage in order to get a specific type.

# Order of Operations

There is a given order of operations to operators. They are outlined in this table.

| Operators | Description | Precedence | Associativity |
|-----------|-------------|------------|---------------|
| `!`<br>`-`<br>`*`<br>`&` | Boolean negation<br>Integer negation<br>Pointer dereference<br>Address of | 1 | Unary |
| `*`<br>`/` | Multiplication<br>Division | 2 | Left-to-right |
| `+`<br>`-` | Addition<br>Subtraction | 3 | Left-to-right |
| `&`<br>`\|`<br>`^` | Bitwise AND<br>Bitwise OR<br>Bitwise XOR | 4 | Left-to-right |
| `<<`<br>`>>` | Bitwise left shift<br>Bitwise right shift | 5 | Left-to-right |
| `>=`<br>`<=`<br>`>`<br>`<`<br>`==`<br>`!=`<br>\* | Greater than or equal<br>Less than or equal<br>Greater than<br>Less than<br>Equals<br>Not equals | 6 | Left-to-right |
| `/\`<br>`\/` | Conjunction<br>Disjunction | 7 | Left-to-right |
| `=>`<br>`<->` | Implication<br>Mutual implication | 8 | Right-to-left |

\*The verification language does not support chained comparison operators like `1 < 2 < 3`. All comparison operators return a boolean value, so the prior proposition should be written `1 < 2 /\ 2 < 3`.

# Usage

The verification language is written inside of `#pragma` statements annotating C++ code.

## Requires

The `requires` clause is used to annotate a function body and specifies a precondition that must be met before a function call. Preconditions are checked at every call site, and are given as assumptions for verification of the function body itself.

Example:

```cpp
#pragma castor requires x > 0
int always_returns_negative_number(int x) {
    return -x;
}
```

## Ensures

The `ensures` clause is used to annotate a function body and specifies a postcondition that must be met after a function call. Postconditions are used at function callsites to determine the behavior of a function.

Example:

```cpp
#pragma castor ensures result == x
int identity(int x) {
    return x;
}
```

## Invariant

The `invariant` clause is used to annotate both loops and function bodies. When used to annotate a function body, it specifies that a given condition must hold both on entry and exit to the function (i.e., it is equivalent to both a `requires` and an `ensures`). When used to annotate a loop, it specifies that a given condition must hold at both the beginning and ending of a single iteration.

Examples:

```cpp
class Dummy {
private:
    int p_x;

public:
    #pragma castor invariant valid(this)
    #pragma castor ensures this->p_x == x
    Dummy(int x) {
        this->p_x = x;
    }
};
```

```cpp
#pragma castor invariant 0 <= i /\ i <= 10
for (int i = 0; i < 10; i++) { }
```

## Variant

The `variant` clause annotates loops and is used to prove termination of a loop. A `variant` should return a scalar that is provably decreasing, and that the loop should terminate once it hits 0.

Example:

```cpp
#pragma castor variant 10 - i
for (int i = 0; i < 10; i++) { }
```

## Writes

The `writes` clause annotates both function bodies and loops, and is used to assert the side effects of a function. In the case that a function has no side effects, a `no_write` clause can be used.

Examples:

```cpp
#pragma castor writes *x
void increment(int* x) {
    *x += 1;
}
```

```cpp
#pragma castor no_write
int add(int a, int b) {
    return a + b;
}
```

**Note:** In the absence of a `writes`/`no_write` clause as a function annotation, any code which calls the function may not be able to prove that other variables have not been modified. It is good practice to annotate every function and loop with a `writes` clause.

## Frees

**NOTE: This VC type is only necessary if super-dangerous dynamic memory allocation is enabled. If disabled (default), Castor will automatically manage `frees` clauses and will warn if the user attempts to use them.**

The `frees` clause annotates both function bodies and loops, and is used to assert that a variable has been freed via `delete`. In the case that a function frees no memory, a `no_free` clause can be used.

Examples:

```cpp
#pragma castor frees *x
void increment(int* x) {
    delete x;
}
```

```cpp
#pragma castor no_free
int add(int a, int b) {
    return a + b;
}
```

**Note:** In the absence of a `frees`/`no_free` clause as a function annotation, any code which calls the function may not be able to prove that other variables have not been freed. It is good practice to annotate every function and loop with a `frees` clause.

## Assert

The `assert` clause can be used to assert that a condition holds true at some point during code execution. It is used like a statement in a function body.

Example:

```cpp
int negate(int x) {
    int neg_x = -x;
    #pragma castor assert neg_x == -x
    return neg_x;
}
```

## Assume

The `assume` clause functions very similarly to the `assert` clause, except it is taken as truth without verification. **Use the `assume` clause with caution, since it can let you prove things that aren't true or introduce an inconsistency.**

Example:

```cpp
#pragma castor ensures result == 5
int returns_5_on_assumption() {
    int return_value;
    #pragma castor assume return_value == 5
    return return_value;
}
```

## Lemma

The `lemma` clause is used for proving propositions in global namespace, which are then used as premises for all function VC proofs. Lemmas are themselves proof obligations, so inconsistent lemmas should not prove.

Example:

```cpp
#pragma castor lemma uint8_xor_allbits_is_negation: forall uint8: x. x ^ UCHAR_MAX == ~x 

#pragma castor ensures result == ~x 
uint8_t xor_allbits(uint8_t x) {
    return x ^ UCHAR_MAX;
}
```

## Axiom

The `axiom` clause is used for stating propositions in global namespace, which are then used as premises for all function VC proofs. Axioms are not proof obligations, so inconsistent axioms are likely to cause all proofs to pass. Smoke testing should be done when using axioms.

Example:

```cpp
#pragma castor axiom uint8_xor_allbits_is_negation: forall uint8: x. x ^ UCHAR_MAX == ~x 

#pragma castor ensures result == ~x 
uint8_t xor_allbits(uint8_t x) {
    return x ^ UCHAR_MAX;
}
```

## Release

This software manual is released as LLNL-SM-2018190.