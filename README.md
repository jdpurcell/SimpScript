# SimpScript

*Putting simplicity on a pedestal*

SimpScript is a small scripting language for automating tasks inside an application. The application supplies the functions you can call and the properties you can access. SimpScript gives you variables, decisions, loops and functions to put those calls together.

For example, a script in an image viewer might skip ahead five files:

```text
for i = 0 while i < 5
    window.nextFile()
end
```

The loop starts at zero, checks its condition before each iteration and increments by one. To count by a different amount, add a clause such as `step 2` after the condition. The image viewer supplies `window.nextFile`. Each host defines its own scripting API.

## Reading a script

- Declare a variable with `var`. It can hold a number, string, boolean or function reference. Once its type is established, it keeps that type, even if you assign `null`. Use `??` to supply a fallback, as in `var caption = title ?? "Untitled"`.
- Write one statement per line. Start a continued line with `...` followed by a space. A `#` starts a comment, and `end` closes a block. Indentation is for readability.
- Use `=` for assignment in a statement and equality in an expression. In `if width = height`, the comparison produces a boolean. Combine conditions with `and`, `or` and `not`.
- Use `if` to choose which statements run and `when` to choose a value. Both `while` and `for` loops support `break` and `continue`.

## Example scripts

### Describe an image

This helper works entirely in the core language. The first matching `when` branch supplies the result. Argument labels are optional and follow the parameter order.

```text
function describeImage(width, height)
    return
    ... when width = height then "Square"
    ... when width > height then "Landscape"
    ... else "Portrait"
end

var label = describeImage(width: 1920, height: 1080)  # "Landscape"
```

### Turn a signed jump into file navigation

A positive distance moves forward through the files, and a negative distance moves backward. The script chooses a navigation function once, stores it in a variable and calls it on each iteration.

```text
function jump(distance)
    if distance = 0
        return
    end

    var move = when distance > 0 then window.nextFile else window.previousFile
    var count = when distance > 0 then distance else -distance

    for i = 0 while i < count
        move()
    end
end

jump(-3)  # Go back three files
```

### Find the next highly rated photo

Suppose the viewer lets you rate photos from one to five stars. This script skips unrated photos and stops on the next one that meets your threshold. Inside a function, `global.minimumStars` reads the variable declared at the top of the script. Each script run starts with fresh variables, including globals.

```text
var minimumStars = 4

function isHighlyRated()
    var stars = window.@rating ?? 0  # Read the viewer’s rating property, using 0 for an unrated photo
    return stars >= global.minimumStars
end

while window.hasNextFile()
    window.nextFile()
    if isHighlyRated()
        return
    end
end

window.showMessage("No more highly rated photos.")
```

## Why SimpScript?

SimpScript is designed for applications that want to offer scripting without adopting an entire general-purpose programming environment.

The host chooses which application functions, properties, and collections scripts can access, along with any utility functions it wants to offer.

This separation allows hosts to expose existing native data structures, live application state, or general-purpose collections through a common interface, without requiring the interpreter to understand their underlying implementation.

- **Small core:** A deliberately limited set of language features with no mandatory standard library.
- **Host flexibility:** The application determines which capabilities are available and how they behave.
- **Predictable semantics:** Variables keep their type once established, expressions have a defined evaluation order, and values are never implicitly converted.
- **Implementation independence:** A detailed specification designed to be practical to implement in different programming languages and environments.

SimpScript may be a good fit if you want something more capable than a macro language, but don't need the breadth or complexity of a general-purpose scripting language.

## Specification

The [SimpScript language specification](SimpScript-Specification.md) is the working reference for syntax and behavior, including scope, function calls, operators and null values. The specification is available under the [MIT License](LICENSE.txt).
