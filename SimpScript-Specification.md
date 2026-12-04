# SimpScript core language specification

**Status — working draft.** SimpScript is a small, host-embedded language. Its rules describe observable script behavior independently of the implementation language. Host function and property names in examples illustrate application behavior.

## 1. Lexical structure

### Source text and logical lines

Source files use UTF-8. Ignore one optional UTF-8 byte order mark at the beginning of the file. Invalid UTF-8 is a validation error. LF, CRLF and lone CR each count as one physical newline and may occur in the same file. End of file terminates the final logical line. Outside strings and comments, the only horizontal whitespace characters are ASCII space and tab.

A statement or block header occupies one logical line. A physical newline ends the logical line unless the next nonblank, non-comment line begins with the continuation marker. The marker consists of three periods (`...`) preceded only by optional horizontal whitespace on that line and followed by at least one space or tab. Join the continued text to the preceding logical line with a token boundary. A continuation needs a preceding logical line. Parentheses and trailing operators do not grant implicit continuation.

Each multi-character operator is a single token. Its characters must be adjacent on the same physical line.

Outside a string, `#` begins a comment extending to the end of the **physical** line. Comments may follow code. Blank and comment-only lines are ignored, including between continued lines. Use a separate `#` on each line of a longer comment.

Indentation is cosmetic. The recommended style aligns each continuation marker with the beginning of the statement it continues, including inside nested blocks.

```text
if hasImage()
    if getWidth() > 1000 and
    # Both dimensions must exceed the threshold.
    ... getHeight() > 1000
        zoomFit()
    end
end
```

### Identifiers and reserved words

Identifiers match `[A-Za-z_][A-Za-z0-9_]*`. Names are case-sensitive across variables, parameters, functions and argument labels. Match the entire identifier before testing whether it is a reserved word. The following lowercase spellings are reserved wherever an identifier is expected:

```text
and       break     continue  else      end       false
for       foreach   function  global    if        in
not       null      or        return    step      then
true      var       when      while
```

`IF`, `ifReady`, `number`, `string` and `boolean` are ordinary identifiers. The boolean literals are `true` and `false`. The literal `null` denotes an untyped null.

A property identifier (`PROPERTY_IDENT`) is a single token consisting of `@` immediately followed by a non-reserved identifier on the same physical line. Ordinary spacing and continuation rules apply on either side of each dot in a qualified name. For example, `window . @zoom` is valid, while `window.@ zoom` and `window.@end` are invalid.

### Numeric literals

A numeric literal matches one of these regular expressions using ASCII characters. Parsing is independent of the host locale.

| Form | Pattern | Examples |
| --- | --- | --- |
| Decimal | `[0-9]+(\.[0-9]+)?([eE][+-]?[0-9]+)?` | `007`, `0.5`, `12.75`, `1e-6`, `2.5E+4` |
| Hexadecimal integer | `0[xX][0-9A-Fa-f]+` | `0xFF`, `0Xff`, `0xFF8800` |

Leading zeros in a decimal literal retain base ten. A decimal point requires digits on both sides. A leading minus is a unary operator, as in `-0.5` or `-0xFF`. A leading plus is invalid. A sign immediately after a decimal exponent marker belongs to the literal.

An identifier character immediately following a numeric literal makes the token invalid. Malformed forms such as `.5`, `1.`, `1e+`, `12abc`, `0x`, `0xFG`, `0x1.8`, `0b10` and `1_000` are validation errors.

Both forms produce the `number` type. Convert the exact mathematical value to IEEE 754 binary64 using round-to-nearest, ties-to-even. If conversion overflows to infinity, the literal yields a number-typed null. An implementation may warn about a well-formed overflowing literal. Overflow alone is not a validation error. For example, `1e999 ?? 1` evaluates to `1` because `1e999` yields a number-typed null. Because a leading minus is a unary operator, `-1e999` is evaluated as `-(1e999)`. Negating the resulting null raises a runtime error.

For hexadecimal literals, `0xFF = 255` is true, and `0x10000000000000000` represents 2⁶⁴ exactly. Hexadecimal conversion uses the same rounding and overflow rules even when the integer exceeds the host's fixed-width integer range.

### String literals

Double quotes delimit a string on a single physical line. Preserve its Unicode text without normalization. Within a string, `#` and `...` are ordinary text. A backslash introduces one of the following escapes:

| Escape | Character |
| --- | --- |
| `\"` | Double quote (U+0022) |
| `\\` | Backslash (U+005C) |
| `\n` | Line feed (U+000A) |
| `\r` | Carriage return (U+000D) |
| `\t` | Tab (U+0009) |

An unknown escape or a missing closing quote before a physical newline or end of file is a validation error, including in unreachable code. For example, `"C:\\Pictures"` represents a path with one backslash. The spelling `"C:\Pictures"` contains the invalid escape `\P`.

## 2. Values, null and assignment compatibility

A value has a null status and may have an **associated type**. The associated types are number, string, boolean, function reference and collection reference. A non-null value always has an associated type. A null value can carry any of those types or be untyped. Void describes a function's lack of a result and is never a value.

A string is a sequence of Unicode scalar values.

Each variable instance starts with no established type. Initialization and subsequent assignment use the same rules. The first incoming value with an associated type establishes the variable's type, **even when the incoming value is null**. Once established, the type lasts for that instance's lifetime.

| Destination before assignment | Incoming value | Result |
| --- | --- | --- |
| No established type | Untyped null | Remains untyped and null |
| No established type | Value associated with type T | Establishes T and takes the incoming value |
| Established type T | Untyped null | Becomes null and retains T |
| Established type T | Value associated with T | Takes the incoming value, including its null status |
| Established type T | Value associated with another type | Runtime error, even if either or both values are null |

Reading a variable produces its current value with its associated type. Copying a value, passing an argument and returning a value all preserve that information. Each new instance of a local variable or parameter establishes its type independently. There are no implicit conversions.

```text
var a = 3
a = null          # Number-typed null
var b = a         # Establishes b as number
a = 4             # b is still null
b = "four"        # Runtime error
```

### Collection references

The host creates collections and supplies references to them as values. Scripts can copy, pass and return these references. Copying a reference preserves the collection’s identity and shares its contents. All collections have the same associated type regardless of their keys, elements or supported operations. Distinct collections may share a description and still compare unequal. A variable established as a collection reference may hold collections with different descriptions under the ordinary assignment and typed-null rules. The core language provides no collection literal or constructor.

The host defines whether a collection is a snapshot or a live view and what happens when the underlying data changes. A retained reference must remain safe to copy, compare and release. If the host invalidates its contents, subsequent attempts to access them raise a runtime error.

### Numbers

Numbers use IEEE 754 binary64. Each numeric arithmetic operator rounds its own result to binary64 using round-to-nearest, ties-to-even. Subnormal values and signed zero are preserved. Positive and negative zero compare equal.

Whenever a calculation produces NaN or either infinity, the result is immediately a **number-typed null**. The runtime discards the non-finite number. The same rule applies to numeric values supplied by the host. Normalization applies to intermediate expressions and requires no assignment. Arithmetic requires non-null operands of the appropriate type.

In `a * b + c`, round and normalize the product before evaluating the addition. Implementations may use wider precision or fused instructions internally only when they preserve the observable behavior of the individual operators.

| Expression | Result |
| --- | --- |
| `1 / 0` | Number-typed null |
| `0 / 0` | Number-typed null |
| `(1 / 0) = null` | `true` |
| `(1 / 0) + 2` | Runtime error because the addition receives null |
| `(1e308 * 2) - 1e308` | Runtime error because the product overflows and the subtraction receives null |

## 3. Declarations, blocks and global variables

`var name` declares exactly one variable. Its initializer is optional. Omitting it has the same effect as initializing with the literal `null`. A declaration takes no type annotation. Parameters and loop variables are declared by their respective constructs.

A variable enters scope after its declaration's initializer. An ordinary variable reference before the declaration, including a reference in its own initializer, is invalid. Reading or assigning an undeclared name is a validation error, including in an unreachable branch.

Variables are lexically block scoped. Each conditional branch and each loop body has its own scope. Loop-body locals are fresh on every iteration. Declaring a name that is already visible through unqualified lookup is an error. Independent sibling scopes may reuse a name. Variables and functions share the unqualified namespace. A function's visibility throughout its declaring block makes a conflicting declaration invalid in either textual order.

A host may expose a function under an unqualified name such as `zoomFit` or a **host-qualified name** such as `window.setSortMode`. A host may also expose a property under a qualified name such as `window.@zoom`. A host-qualified name consists of a namespace path followed by a dot and a member. The path contains one or more dot-separated identifiers. Its first identifier is the namespace root. Every segment follows the case-sensitive identifier rules in §1. Only a property’s final segment carries the `@` marker. Each namespace path and member name identifies at most one binding. For example, `app.settings.@sortMode = 0` writes a property, `app.settings.resetSortMode()` calls a function, and `var reset = app.settings.resetSortMode` takes a reference to that function. Leading, trailing and consecutive dots are invalid. The reserved word `global` retains its meaning as the qualifier for script globals.

Host bindings are visible throughout the script, including inside functions. An unqualified host function name or a registered namespace root conflicts with any script variable, parameter, loop variable or function of the same name. Such a conflict is a validation error. A host must also keep its namespace roots distinct from its unqualified function names. Only roots registered by the host are reserved in this way. A qualified binding introduces only its root into unqualified lookup. For example, registering `app.settings.@sortMode` leaves both `settings` and `sortMode` available as script names.

Resolve the full qualified name against the host bindings during validation. An unregistered qualified name, or the use of function syntax for a property or property syntax for a function, is a validation error, including in unreachable code. Only properties can be assigned through a host-qualified name.

A namespace path alone supplies no value. A qualified binding may have the same sequence of identifiers as a namespace path for other bindings. Resolving a longer name never evaluates a binding at a shorter prefix. For example, if the host registers both `app.@settings` and `app.settings.@sortMode`, reading `app.settings.@sortMode` invokes only the `sortMode` getter.

Only a variable declared directly in the outermost script block is a **global variable**. A function must use `global.name` to read or write it. A function may therefore have a local or parameter with the same name. At script level, an in-scope global can also be accessed by its unqualified name. The qualified form is valid both inside and outside functions.

```text
var zoom = 2

function scaledZoom(zoom)
    return zoom * global.zoom
end
```

A function may refer to a global declared later in the script. An undeclared global name is a validation error. Accessing a declared global before its declaration has executed is a runtime error. Script variables have no language-defined persistence between executions. The host may provide persistent state.

### Host properties

The host registers a getter, a setter or both for each property. For a directly named host property, validate the required accessors before execution, including in unreachable code. A read requires a getter, a simple assignment requires a setter, and a compound assignment requires both. Validation never invokes an accessor.

Evaluating a property read invokes its getter once and produces the returned SimpScript value, preserving its associated type and null status. A skipped expression, such as the unselected arm of a `when`, performs no read. A simple assignment evaluates the right-hand expression once and passes its value to the setter once, without reading the property first. The host defines which values the setter accepts and what the getter returns. The interpreter tracks no established type for a property. If an accessor reports failure, execution stops with a runtime error.

```text
var original = window.@zoom
window.@zoom = 1
window.@zoom *= 1.25
```

### Collection operations

For each kind of collection it supplies, the host registers a description of the supported operations: an optional indexed getter, an optional indexed setter, named properties with getters or setters or both, and optional enumeration. These capabilities are independent. Property names use the ordinary property identifier rules. Names such as `@count` and `@keys` have host-defined meanings. Collections have no language-defined methods.

Each registered description has a distinct identity. Its declared capabilities are fixed from validation through the end of execution, and each collection retains its description and declared capabilities throughout its lifetime. An operation may still fail at runtime because of application state. For example, if evaluating the right-hand side of a compound assignment locks the settings, the registered setter may report a runtime error when invoked.

A host binding that promises a particular collection description declares it with its result. The same declaration may be made for a collection property or indexed getter returning another collection. A result with a declared description must be a collection-typed null or a reference to a collection with the exact registered description. Returning a collection with a separately registered description violates this requirement even if both descriptions declare identical operations. A violation raises a runtime error when the result is produced.

When the receiver is a directly named host property or directly called host function with a declared collection description, validate the requested operation against that description before execution, including in unreachable code. Carry a declared result description through successive property reads and index operations. Grouping parentheses preserve this information. Missing properties, accessors or enumeration support are validation errors in these cases. Validation never invokes host code to discover a collection’s capabilities.

In all other cases the receiver has no statically declared description. Check the operation against the actual collection at runtime when the expression executes. This includes receivers obtained from variables (including globals), parameters, indirect calls and script-function results. Do not infer a variable’s description from its assignments. For example, if the description of `app.@recentFiles` has no `@total`, then `app.@recentFiles.@total` fails validation. After `var files = app.@recentFiles`, `files.@total` raises an error only if evaluated.

## 4. Expressions and operators

| Operation | Syntax | Evaluation |
| --- | --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%` | Numeric addition, subtraction, multiplication, division and remainder. A leading minus negates a number. |
| Concatenation | `+` | Two non-null strings produce their concatenation. |
| Equality | `=`, `!=` | Compare compatible values as specified below. |
| Ordering | `<`, `<=`, `>`, `>=` | Require two non-null numbers and produce a boolean. A null or nonnumeric operand is a runtime error. |
| Logic | `not`, `and`, `or` | Require non-null boolean values from evaluated operands. `and` skips its right operand when the left is false. `or` skips it when the left is true. |
| Null coalescing | `??` | Evaluate a fallback only for a null left operand. Apply assignment compatibility to that replacement. |
| Grouping | `(expression)` | Evaluate the enclosed expression as a unit. |

At statement level, `target = expression` writes to a script variable (including a qualified global), a host property, a collection property or an indexed entry. In an expression, `=` always tests equality. Thus `if a = b` tests equality and `same = a = b` stores the result of that test. Assignments cannot be used as expressions.

Compound assignment supports `+=`, `-=`, `*=`, `/=` and `%=`. Read and save the target value once, then evaluate the right-hand expression once. Apply the corresponding binary operator to the saved value and the right-hand result, in that order, using its ordinary operand and result rules. Write the result back once, using variable assignment compatibility (§2) or the target’s property or indexed setter. If any step fails, skip the remaining steps. For example, `window.@zoom *= factor()` calls the getter before `factor()`, and the setter receives the product even if `factor()` changed the zoom in the meantime. If `n` holds a non-null number, `n /= 0` and `n %= 0` each store a number-typed null. Only `+=` also supports string concatenation.

### Indexing and collection properties

In `receiver[key]` and `receiver.@name`, evaluate the receiver exactly once. Require a non-null collection supporting the requested operation before evaluating a key or right-hand expression. A failed runtime check stops evaluation immediately. For indexed access, evaluate the key once and pass its SimpScript value, including associated type and null status, without conversion. The host defines accepted keys and values, index bases, key comparison, missing-key behavior and whether writing a new key inserts an entry. An accessor failure raises a runtime error and skips all later steps.

| Operation | Required accessors | Order after checking the receiver |
| --- | --- | --- |
| Read | Getter | Evaluate the key if indexed, then call the getter once and return its value. |
| Simple assignment | Setter | Evaluate the key if indexed, then the right-hand side, then call the setter once. |
| Compound assignment | Getter and setter | Evaluate the key if indexed, read once, evaluate the right-hand side, apply the binary operator, then write once using the saved receiver and key. |

For example, `app.@settings["sortmode"] = 0` reads the host property and invokes the collection’s indexed setter. A getter-only host property can supply this collection. In `app.@recentFiles.@count`, the first getter supplies the collection and the second reads its count. By contrast, `app.recentFiles.@count` resolves a single qualified host binding under §3. For a registered namespace root, consume the entire sequence of dot-separated identifiers, ending at the first property identifier if present, and resolve that complete name under §3. Subsequent postfix operations act on the resulting value. A script variable such as `files` in `files.@count` supplies the receiver directly.

Calls, indexing and collection property access may be chained in source order. For example, `window.@metadata["EXIF"]["Artist"]` performs two lookups, and `callbacks["open"]()` calls the function reference returned by the lookup.

### Precedence and evaluation order

The table lists expression forms from strongest to weakest binding. Parentheses override the default grouping.

| Expression form | Grouping at the same precedence |
| --- | --- |
| Call `f(...)`, index `c[k]`, collection property `c.@name` | Left to right |
| Unary `-` | Right to left |
| `*`, `/`, `%` | Left to right |
| Binary `+`, `-` | Left to right |
| `=`, `!=`, `<`, `<=`, `>`, `>=` | Non-associative |
| Prefix `not` | Right to left |
| `??` | Right to left |
| `and` | Left to right |
| `or` | Left to right |
| `when … then … else …` | A directly nested `when` requires grouping parentheses. |

For example, `not width = height and ready` groups as `(not (width = height)) and ready`. Likewise, `enabled ?? false and ready` groups as `(enabled ?? false) and ready`.

Using one comparison directly as an operand of another requires parentheses. Both `if low <= zoom <= high` and `if a = b = c` are validation errors. Write a range test as `low <= zoom and zoom <= high`. To compare a boolean result with another value, write the grouping explicitly, as in `(width = height) = expected`.

Evaluate operands from left to right within each expression. In `first() + second() * third()`, the calls run in source order, then multiplication precedes addition. For binary arithmetic, equality and ordering operators, evaluate the left operand and then the right operand. Once both evaluations succeed, check the operator’s operand requirements and compute the result. If evaluating either operand raises a runtime error, evaluation stops immediately. Thus `null + getValue()` calls `getValue()` before addition reports an invalid operand, whereas `(-null) + getValue()` fails during negation before the call.

For a call, evaluate the function expression before its arguments. Short-circuit operators and `when` skip operands or branches as specified below and in the operator table above.

### Floating-point remainder

The expression `x % y` requires two non-null numbers. A null or nonnumeric operand is a runtime error. If `y` is positive or negative zero, the result is a number-typed null.

For a nonzero divisor, the result is the mathematical value `x − n × y`, where `n` is the exact quotient of `x` and `y` truncated toward zero. This definition uses exact intermediates. The result has the sign of `x`, including when it is zero, and its magnitude is less than the magnitude of `y`.

| Expression | Result |
| --- | --- |
| `7 % 4` | `3` |
| `-5.5 % 2` | `-1.5` |
| `5.5 % -2` | `1.5` |
| `-6 % 3` | Negative zero |
| `5 % 0` | Number-typed null |
| `null % 2` | Runtime error |

### Equality

First check compatibility. If both operands have associated types and those types differ, comparison is a runtime error. An untyped null is compatible with every value for this check.

For compatible operands, two nulls compare equal. Exactly one null compares unequal. Two non-null values compare by numeric, string or boolean value, by function reference identity (§6), or by collection identity (§2). The inequality operator inverts a successful equality result and uses the same compatibility check.

Two non-null strings compare equal if they contain the same sequence of Unicode scalar values. Comparison is case-sensitive and independent of locale, with no Unicode normalization. For example, a string containing U+00E9 compares unequal to one containing U+0065 followed by U+0301, even though both can display as é.

| Left operand | Right operand | Result of equality |
| --- | --- | --- |
| Number-typed null | Untyped null | `true` |
| Number-typed null | Number-typed null | `true` |
| Number-typed null | `0` | `false` |
| Number-typed null | String-typed null | Runtime error |
| `10` | `"10"` | Runtime error |

### Null coalescing

Evaluate the left operand once. If it is non-null, return it unchanged and skip the right operand. Otherwise evaluate the right operand and apply the assignment rules in §2 as though replacing the left value in a temporary. This operation never writes back to the left operand. Coalescing associates right to left.

| Expression | Result |
| --- | --- |
| `null ?? "Unknown"` | `"Unknown"` |
| `(1 / 0) ?? 5` | `5` |
| `(1 / 0) ?? null` | Number-typed null |
| `(1 / 0) ?? "Unknown"` | Runtime error |
| `5 ?? "Unknown"` | `5` |
| `a ?? b ?? c` | Evaluates as `a ?? (b ?? c)`. A non-null `a` skips both remaining operands. |

### Conditional value expressions

```text
var orientation =
... when width = height then "Square"
... when width > height then "Landscape"
... else "Portrait"
```

A `when` expression has one or more `when condition then expression` arms and a required final `else expression`. It has no closing `end`. Evaluate conditions in order until the first true one. Evaluate only that arm's value expression, or the fallback if all conditions are false. Each tested condition must produce a non-null boolean.

Return the selected value with its associated type and null status. Separate arms may produce different types. Any subsequent assignment checks only the selected value. A `when` used directly as the condition, branch value, or fallback of another `when` must be enclosed in grouping parentheses, as in `when active then (when ready then 1 else 2) else 0`. A function argument accepts a full expression, so `when ready then calculate(when reverse then -1 else 1) else 0` needs no additional parentheses.

Each branch must supply a value. A directly named void call used as a branch value is a validation error, even in an unselected branch. If the call target is determined at runtime, the return-value check occurs only when the branch is selected, before evaluating the call's arguments or invoking the target.

## 5. Statements and control flow

### Standalone calls

A function call may be used as a standalone statement. Execute the call and discard any returned value. Ignore grouping parentheses around the entire expression when determining whether it is a standalone call. For example, `(zoomFit())` is valid even if `zoomFit` is void. Any expression whose outermost operation is not a call is a validation error as a standalone statement, even if it contains calls. Assignment and compound assignment are separate statement forms.

For example, `var ok = when ready then save() else cancel()` is valid if both functions return values. The same `when` expression on a line by itself is invalid.

### Script-level return

Outside a function, a bare `return` ends the current script execution normally, with no result value. This applies inside conditional branches and loops as well as directly in the outermost block.

```text
if not hasImage()
    return
end

zoomFit()
```

A `return expression` outside a function is a validation error, even in unreachable code. This includes `return null`. Inside a function, `return` applies only to that function invocation (§6).

### Conditional statements

```text
if width = height
    showSquare()
else if width > height
    showLandscape()
else
    showPortrait()
end
```

The header ends at the logical newline. Parentheses around a condition are optional. Each `else if` and the final `else` are optional. Evaluate conditions in order, execute at most one branch and resume after the common `end`. Every tested condition must yield a non-null boolean.

### Loops

```text
while hasNextImage()
    nextImage()
end

for i = 0 while i < 10 step 2
    visit(i)
end
```

A `while` loop tests its condition before each iteration. A `for name = initializer while condition [step expression]` loop implicitly declares its loop variable. The name must be available for declaration. Its scope covers the condition, step and body, and ends at the loop's closing `end`.

Evaluate the initializer once, outside the loop variable's scope and before the first condition check. It must produce a non-null number, even if the body will never execute. Any other value is a runtime error. Initialize the loop variable with that number, then test the condition. Each test must produce a non-null boolean.

When the body reaches its end or executes `continue`, perform `i += stepExpression`, where `i` denotes the loop variable and an omitted step expression is `1`. As with compound assignment, read and save the loop variable’s value before evaluating the step expression once. The step must produce a non-null number or a runtime error occurs. Positive, negative, fractional and zero steps are valid. After the assignment, retest the condition. A false condition, `break` or `return` exits the loop without evaluating another step. In the example above, `visit` receives 0, 2, 4, 6 and 8.

The body may assign to the loop variable under the ordinary assignment rules. For example, assigning 10 with the default step makes the next condition see 11. Assigning `null` preserves the variable's number type. If the counter is still null at the increment, addition raises a runtime error. If two valid numbers overflow during the increment, the counter becomes a number-typed null.

| Statement | In a while loop | In a for loop |
| --- | --- | --- |
| `break` | Exit immediately | Exit immediately, skipping the step |
| `continue` | Skip the remaining body and retest | Skip the remaining body, perform the step and retest |

Both statements target the innermost enclosing loop in the same function or script body. A loop outside the current function cannot be targeted. Either statement without an eligible loop is invalid.

### Collection iteration

```text
foreach path in app.@recentFiles
    window.showStatus(path)
end
```

Evaluate the expression after `in` once, outside the loop variable’s scope. Require a non-null collection supporting enumeration (§3) and obtain an enumerator for this loop. Each entry into a loop requests its own enumeration. If nested loops enumerate the same collection, advancing or releasing the inner enumerator leaves the outer cursor in place. A host that cannot support simultaneous enumerations may report a runtime error when the inner loop requests its enumerator. Request one item at a time, including for lazy sequences. Each request either yields a SimpScript value (possibly null), reports the end of the sequence, or raises a runtime error. Only a yielded value starts an iteration. Enumeration uses the host’s enumerator independently of indexing or any count property.

Each iteration implicitly declares a fresh loop variable scoped to the body, subject to ordinary name-conflict rules. Initialize it from the yielded value using §2. Reassigning it changes only that iteration’s variable. Successive items may have different associated types.

Reaching the end of the body or executing `continue` requests the next item. On exhaustion, `break`, `return` or error, release this loop’s enumerator without requesting another item. The host defines the order and values yielded (including whether a dictionary yields keys or values) and how changes to the collection affect an active enumeration.

## 6. Functions

### Declaration and visibility

`function name(parameter, ...)` begins a function declaration, and `end` closes it. The comma-separated parameter list may be empty. Each parameter is a local variable in the function's outermost block. Names are unique under the ordinary declaration rules.

Named functions may be declared in any statement block, including another function, a conditional branch or a loop body. A function name is visible throughout its declaring block, including before the declaration. A nested function may call itself and lexically visible sibling or enclosing functions. Forward calls and mutual recursion are valid.

A nested function cannot capture variables or parameters from an enclosing function or block. It may use its own parameters and locals, visible function declarations and explicitly qualified globals. A reference to it may escape the declaring block and remain callable within the same script execution.

### Function references and invocation

A function name used as a value produces a reference to its script declaration or host binding. For example, if the host exposes `window.setSortMode`, both `window.setSortMode(2)` and a call through the reference stored by `var changeSort = window.setSortMode` invoke the same binding. The latter call is written `changeSort(2)`. The host determines the application context in which its binding operates. Function reference is a single associated type, independent of arity or return behavior. All function declarations are named.

Every function reference belongs to the script execution that created it, whether it identifies a script declaration or a host binding. Copying, passing, storing or returning a reference preserves its originating execution. A host may retain a reference after that execution ends, including in a persistent collection. Retaining the reference does not keep the execution alive.

Two non-null function references compare equal exactly when they originate in the same execution and identify the same script declaration or the same host binding. Repeated entries into a declaring block during one script execution preserve the declaration’s identity.

```text
function getComparer(greaterThan)
    function greater(a, b)
        return a > b
    end

    function less(a, b)
        return a < b
    end

    return
    ... when greaterThan then greater
    ... else less
end

var compare = getComparer(true)
var first = compare(3, 2)  # true
var second = getComparer(false)(3, 2)  # false
```

All calls use `expression(arguments)`. The target expression may be a function name, a variable or parameter, or another expression such as a preceding call. Execute a call in this order:

1. Evaluate the target expression exactly once and retain its value. Require a non-null function reference whose originating execution is the current script execution. If this check fails, raise a runtime error before evaluating any argument or invoking the target.
2. Check the argument count and every supplied label against the resolved function's declaration. If the context requires a value, the function must be value-returning. A failed runtime check raises an error before any argument expression runs or the target is invoked.
3. Evaluate the argument expressions from left to right.
4. Invoke the resolved function with the resulting values. For a script function, enforce the call-depth limit before entering its body.

Suppose `getCallback()` returns a function with one parameter. In `getCallback()(first(), second())`, `getCallback()` runs once. The outer call then fails its argument-count check before either `first()` or `second()` runs.

### Call-depth limit

The default maximum is **256 active script-function calls per execution**. The host may configure a different limit. Top-level execution starts at depth 0. Each entry into a script function increases the depth by one, and leaving that call restores the previous depth. Calls through function references, self-recursion and mutual recursion follow the same rule.

An implementation may treat script function references as opaque values when host code receives or returns them. Providing an API for host code to invoke a script function is optional. Host functions, accessors and enumeration operations add no script frame. If any calls back into a script function before returning, the callback counts as one additional call at the current depth.

If entering a script function would exceed the configured limit, raise a runtime error before executing its body. With the default limit, depth 256 is valid and an attempt to enter depth 257 fails. Including the configured limit in the diagnostic is recommended.

### Arguments and parameters

A call supplies exactly one argument per parameter, in declaration order. Overloading, omitted arguments, default values and variadic argument lists are outside this calling convention. Arguments are evaluated left to right and passed by value. Each parameter starts with its argument's associated type and null status. Reassigning the parameter leaves the caller's variable unchanged.

Any subset of arguments may have a positional label. A supplied label must match the parameter name at that position exactly, including case. Labels never change argument order. These rules apply equally to script and host functions, including calls through references.

```text
function choose(condition, first, second)
    return when condition then first else second
end

choose(true, 10, 20)
choose(condition: true, 10, second: 20)
choose(first: 10, condition: true, second: 20)  # Invalid label at position one
```

Arguments to a call are evaluated before entering the function. In this example, an expression passed for `second` is evaluated even when `condition` is true. The `when` inside the function selects between the resulting parameter values.

### Return behavior

Classify each declaration by its own return statements. Ignore returns belonging to nested declarations. Any `return expression`, even in an unreachable branch, makes the function value-returning. In particular, `return null` returns a value. Otherwise the function is void.

| Behavior | Value-returning function | Void function |
| --- | --- | --- |
| `return expression` | Returns the evaluated value, retaining its associated type | Would classify the function as value-returning |
| Bare `return` | Validation error | Exits immediately |
| Execution reaches closing `end` | Runtime error | Finishes normally |
| Call as a standalone statement | Valid, discards the result | Valid |
| Call in any expression context | Produces the returned value | Error |

A function can return values of different associated types on different invocations. A call never establishes a permanent return type or parameter type for future calls.

## 7. Validation and execution

Validate lexical structure, block structure and name resolution before executing the script. This detects violations such as undeclared names, conflicting declarations, mixed bare and value-returning returns, or a misplaced loop control statement even in code that will never execute. When a call names a script function or host function, validate its argument count, argument labels and use in an expression against the script declaration or host binding before execution. When the target is determined at runtime, perform those checks after resolving it and before evaluating any argument.

Apply the collection validation and runtime checks in §§3–5 to named properties, indexing and enumeration. At execution time, enforce value compatibility, operand and condition requirements, initialization of globals and the call-depth limit. A value-returning function that falls through its closing `end` fails on that invocation. Lazy operators and conditional expressions skip evaluation of unselected expressions. Their syntax and names still undergo ordinary validation.

## 8. Normative grammar

The grammar consumes the tokens defined in §1 after comment removal and line continuation. `NL` ends each nonempty logical line, including the final one at end of file. `EOF` ends the token stream. `IDENT` excludes reserved words. `PROPERTY_IDENT` denotes the property identifier token defined in §1. `NUMBER` and `STRING` are literal tokens. Quoted text denotes a terminal, juxtaposition denotes sequence, `|` denotes alternatives, brackets mark an optional part, braces mark repetition, and parentheses group grammar elements.

### Statements

```ebnf
script       = block EOF ;
block        = { statement NL } ;
statement    = "var" IDENT [ "=" expression ]
             | assignmentTarget assignmentOp expression
             | postfix
             | "return" [ expression ] | "break" | "continue"
             | conditional | loop | functionDecl ;

assignmentTarget = variableName | hostProperty | primary { suffix } collectionAccess ;
assignmentOp = "=" | "+=" | "-=" | "*=" | "/=" | "%=" ;

conditional  = "if" expression NL block
               { "else" "if" expression NL block }
               [ "else" NL block ] "end" ;
loop         = "while" expression NL block "end"
             | "for" IDENT "=" expression "while" expression
               [ "step" expression ] NL block "end"
             | "foreach" IDENT "in" expression NL block "end" ;
functionDecl = "function" IDENT "(" [ parameters ] ")" NL block "end" ;
parameters   = IDENT { "," IDENT } ;
```

The `postfix` statement alternative is valid only for a standalone call under §5, ignoring grouping parentheses around the whole expression. Grouping is permitted within the receiver expression. Parentheses enclosing the entire assignment target are invalid. For example, `(files)[0] = value` is valid for a writable index, while `(files[0]) = value` is invalid. The assignment alternative consumes the first assignment operator as part of the statement. For example, `a = not b` assigns the result of `not b` to `a`. The scope, control-flow and call validation rules in §§3–7 also apply.

### Expressions

```ebnf
expression   = whenExpr | disjunction ;
whenExpr     = whenArm { whenArm } "else" disjunction ;
whenArm      = "when" disjunction "then" disjunction ;

disjunction  = conjunction { "or" conjunction } ;
conjunction  = coalescing { "and" coalescing } ;
coalescing   = negation [ "??" coalescing ] ;
negation     = "not" negation | comparison ;
comparison   = sum [ ( "=" | "!=" | "<" | "<=" | ">" | ">=" ) sum ] ;
sum          = product { ( "+" | "-" ) product } ;
product      = unary { ( "*" | "/" | "%" ) unary } ;
unary        = "-" unary | postfix ;
postfix      = primary { suffix } ;
suffix       = "(" [ arguments ] ")" | collectionAccess ;
collectionAccess = "[" expression "]" | "." PROPERTY_IDENT ;
arguments    = argument { "," argument } ;
argument     = [ IDENT ":" ] expression ;
primary      = NUMBER | STRING | "true" | "false" | "null"
             | variableName | hostFunctionName | hostProperty | "(" expression ")" ;
variableName = IDENT | "global" "." IDENT ;
hostNamespace = IDENT { "." IDENT } ;
hostFunctionName = hostNamespace "." IDENT ;
hostProperty = hostNamespace "." PROPERTY_IDENT ;
```

For a name beginning with a registered host namespace root, apply the qualified-name resolution rule in §4 before interpreting subsequent suffixes.

A comparison takes a `sum` on either side. Thus `if a = not b` is invalid, while `if a = (not b)` is valid. A `when` can begin a full expression, as in `return when ready then 2 else 3`. To use it as an arithmetic operand, write `1 + (when ready then 2 else 3)`. The condition and value in each arm and the final fallback use `disjunction` so that directly nested `when` expressions require grouping (§4).

---

Copyright © J.D. Purcell. The SimpScript language specification is licensed under the [MIT License](LICENSE.txt).
