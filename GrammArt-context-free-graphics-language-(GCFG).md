# General info

The langauge is highly inspired by languages use by other tools for creating context free graphics (especially [CInk2](https://cink.applegrew.com/art.html)). The language is **case sensitive**.

The core principle of the language is that you always start in some context with specific properties (such as position, rotation and color). By creating a rule definition you can directly draw something (various types of squares/circles) or make reference to another context with another properties. What's the fun? You can do recursion by referencing the rule in its nested context.

# Dimensions

To make the language more user friendly interpreter by default uses measure 1:10. So initialy all one unit of distance or size have is 10 pixels big. By manipulating with subcontexts you can modify this measure (by size - `s` property, see below).


# Structure of source code

The structure of every code written looks like this:

```
{<global-settings>}

"startshape" <rule-name>

<rule definitions>
```

In optional section `<global-settings>` (this symbol is in curly braces because it's optional) you can define properties of the canvas in the following format (see Global settings).

The keywords of the language are *global*, *rule*, *startshape*, *square*, *circle*, so be aware of them when choosing sum custom identifiers.

Anywhere in the code you can have typical C-style comments (`//` for one line comment or `/*...*/` for multiline one).


## Global settings

```
"global" "{"
    <property1-name>":" <property1-value>,
    <property2-name>":" <property2-value>,
    ...
"}"
```

The following properties are now supported:

`w` - Width of the canvas (default: 500)

`h` - Height of the canvas (default: 500)

`bg`- Background color of the canvas in RGB color scheme: `rgb(<red-channel> <blue-channel> <green-channel>)` (default: `rgb(255 255 255)`)

`bga`- Alpha of the background, 0 means fully transparent background, 1.0 means non-transparent background (default: 1.0)

You can also omit property names and specify properties just by their order or mix these approaches, but be careful explicitly named properties cannot precede any of unnamed ones. If you do not use property, it will be set to its default value.

Example of well-defined global settings may look like this:

```
global { w: 600 h: 800 bg: rgb(0 255 0) }
```

or:

```
global { 600 800 rgb(0 255 0) }
```

Both of examples will prepare canvas with size 600x800 and with green background.

## Starthape statement

Intepreter needs to know with which rule it will start. You have to specify this rule by using the startshape statement:

```
startshape <rule-name>
```

where `rule-name` is name of some of the rules.

## Rule definitions

The most funny part are rule-definitions. You can add as may rule definitions as you want. The general form of the definition is:

```
rule <rule-name> {<rule-weight>} "{" [<descendants>] "}"
```

`rule-name` - Identifier of the rule. Alphanumerical string which has to start with some letter. It does not have to be unique, but be careful, if you make rule definitions with the same name it has special semantics (see below). Also be aware that GCFG has some keywords.

`rule-weight` - Expresses probability that the definition of the rule is chosen if there are more than one definition a rule with the same identifier. Higher weight means higher propability that the interpreter chooses the definition. By default it is set to 1.

`descendants` - Sequence of terminals and non-terminals (see descriptions below).

The particular example of the a rule definition looks like this:

```
rule r { square {} a { x: 5 y: -5 r: 10 } }
```

This definition has the default weight (1) and has two descendants terminal `square` with default properties and non-terminal `a` with modified position and orientation (rotation). As in case of global settings, also here you can omit property names, but you have to also add the size (1), because of ordering of properties of non-terminals:

```
rule r { square {} a { 5 -5 1 10 } }
```


### Terminals

Currently supported terminals are `square`/`circle`. The semantics of using terminals is that interpreter actualy draws something to the canvas. Both types of terminals have the same properties:

`x` - X position of terminal (default: 0)

`y` - Y position of terminal (default: 0)

`s` - Size of terminal (default: 1)

`c` - Color of terminal (default: `rgb(0 0 0)`)

`r` - Rotation (default: 0)

`a` - Alpha of terminal (from 0 to 1.0, default: 1.0)

If you won't use the names of properties, its presumed that order values corresponds to order of properties in which they are mentioned above.

### Non-terminals

The semantics of using non-terminals is that you create new context with (modified) properties. You can specify the following properties of the context:

`x` - X position (default: 0)

`y` - Y position (default: 0)

`s` - Size (default: 1)

`r` - Rotation (default: 0)

`c` - Color (default: `rgb(0 0 0)`)

`a` - Alpha (from 0 to 1.0, default: 1.0)

`cc` - Color change, this color is added to the color of the current context (default: `rgb(0 0 0)`), if any channel is greater than 255 or bellow 0 after the addition, it is clipped to the interval <0, 255>

`ca` - Change of Alpha, this value is added to the alpha of the current context (default: 0.0), if alpha is greater than 1.0 or bellow 0 after addition it is clipped to the correct interval

## Example

```
// Spiral
global { 500 500 rgb(255 50 50) }

startshape r

rule r { a { x: 5 y: -5 r: 10 } }
rule a { square { } a { 1 1 r: 10 s: 0.99 cc: rgb(5 5 5) } }
```

The example has the following semantics:

1. Canvas with size 500x500 with color rgb(255 50 50) on its background is prepared.
2. Interpreter makes table of all rules and its definitions.
3. Rule `r` is chosen as initial one.
4. Intepreter sees exactly one definition of `r` so no random select is applied and that one definition is chosen.
5. Intepreter sees non-terminal `a` as the first descendant, so it creates the new context in which will be everything moved 5 units (50 pixels) to right and 5 units to top and everything will be rotated by 10° CW. Intepreter puts this context at the end of the queue of contexts.
6. Intepreter takes takes a context from the front of the queue. The context has `a` as its "initial rule" and properties described above.
7. Intepreter sees exactly the one definition of `a`, so that one is chosen.
8. Intepreter draws square with default properties modified by the properties of the current context. Then creates another context in which will be everything moved 1 unit to right and 1 u. to bottom, everything will by rotated by 10° and every dimension will be just 99% of the current dimensions (both size and distance), to every channel of the color of the current context is added 5. This context is put to the queue with contexts.
... 



