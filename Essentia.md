# What is Essentia ?
Well I don't know what is essentia or aspects but with this addon you can make a Modular Machinery multiblock that use or produce it. 

# Implementation :
First you need a essentia hatch, input or output according to if you want to consume or produce aspects.
Currenty a essentia hatch can only contain 1 type of aspect in an amount of 250 (like the Thaumcraft warded jar).
However you can place many hatches on the machine to handle severals aspects in the same recipe.

This is a recipe syntax :

{

"type": "aspect",

"io-type": "input",

"aspect": "aer",

"amount": 50

}

type : The requirement type, "aspect" for Essentia requirement.

io-type : The input/Output type.

aspect : The aspect type, see Thaumcraft doc for a full aspect list, will also accepts addons aspects.

amount : The amount consumed/produced by the recipe, min 0 and max 250.

All those fields are required !

# Examples
Recipe that use 5 aer and 5 terra to produce 1000rf/t for 100 ticks : [pastebin](https://pastebin.com/0KR7PrCX)

