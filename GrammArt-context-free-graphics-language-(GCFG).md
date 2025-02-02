# GrammArt context free graphics language (GCFG)

The langauge is highly inspired by languages use by other tools for creating context free graphics (especially [CInk2](https://cink.applegrew.com/art.html)).

The core principle of the language is that you always start in some context with specific properties (such as position, rotation and color). By creating a rule definition you can directly draw something (various types of squares/circles) or make reference to another context with another properties. What's the fun? You can do recursion by referencing the rule in its nested context.


## Structure of source code

The structure of every code written looks like this:

```
{<global-settings>}

startshape <rule-name>

<rule definitions>
```

In optional section `<global-settings>` (this symbol is in curly braces because it's optional) you can define properties of the canvas in the following format (see Global settings).


### Global settings

```
global {
    <property1-name>: <property1-value>,
    <property2-name>: <property2-value>,
    ...
}
```

The following properties are now supported:

`w` - Width of the canvas (default: 500)

`h` - Height of the canvas (default: 500)

`bg`- Background color of the canvas in RGB color scheme: `rgb(<red-channel> <blue-channel> <green-channel>)`) (default: `rgb(255 255 255)`)

You can also omit property names and specify properties just by their order or mix these approaches, but be careful explicitly named properties cannot precede any of unnamed ones. If you do not use property, it will be set to its default value.

