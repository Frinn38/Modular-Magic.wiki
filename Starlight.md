# What is Starlight ?
Starlight is a magic energy system added by [Astral Sorcery](https://www.curseforge.com/minecraft/mc-mods/astral-sorcery).

This starlight is present everywhere in the world but is much concentrated at certain positions and during the night.

There are some other means to collect starlight such as using prisms and lens or a collector crystal that can produce large quantities of starlight.

# Implementation
As usual there is 2 hatches :
 - Starlight Collector Hatch, can collect the starlight in the world and also be linked to a starlight source.
 - Starlight Distributor Hatch, can produce starlight as a collector crystal does it.

Note that you can put the two types of hatches on the same machine to collect and produce starlight.

This is a default implementation of starlight compat :

{

"type": "starlight",

"io-type: "input",

"amount": 1000

}

type : The requirement type, "starlight" for Astral starlight.

io-type : The input/output type.

amount: A positive number, will be the starlight needed/produced by the recipe.

## Starlight Amounts
A little note about the amount of starlight needed to fulfill the astral sorcery altars.
 - Luminous crafting table : 1000 starlight
 - Starlight crafting altar : 2000 starlight
 - Celestial altar : 3000 starlight
 - Iridescent altar : 4000 starlight

# Examples
Recipe that need 1000 starlight to produce 1 bucket of liquid starlight : [pastebin](https://pastebin.com/4FrvnRfh) 

Recipe that produce 100 starlight for 200 ticks (10s) and consume an aquamarine : [pastebin](https://pastebin.com/TkQjtF2G)
