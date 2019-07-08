# What is constellations ?
Constellation is a mechanism added by Astral Sorcery, each night 8 constellations shows up in the sky but the player can only see it if he researched it in a telescope or observatory.

# Implementation
This component only exist in input mod, with a Constellation Detector Hatch you can detect if a constellation is in the sky.

So you can make a recipe that require one ore more constellations to work.

Here is a default json implementation :

{

"type" : "constellation",

"io-type" : "input",

"constellation" : "aevitas"

}

type : The component type, here "constellation".

io-type : The Input/Output mode, only "input" is accepted for this component.

constellation : The constellation name.

Accept all constellations that are properly registrated in astral sorcery (= if a mod add custom constellation, Modular magic can handle it). Default Astral Sorcery constellations are : discidia, armara, evorsio, vicio, aevitas, mineralis, lucerna, bootes, octans, horologium, fornax, pelotrio, gelu, ulteria, alcara, vorux

# Examples
Recipe that need a rock crystal, 1000mb of liquid starlight and the Aevitas constellation to make an Aevitas attuned rock crystal : [pastebin](https://pastebin.com/mGLg8bz6)