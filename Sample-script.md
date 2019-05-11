Below is a sample script I use for testing. It will be updated as more tools are added. Found as the `data/cotton/scripts/test.js` file in a data pack.

```js
//prints "Hello world!" to the console whenever the script, or a function in the script, is run.
print('Hello world!');

//loads the Java class for ScriptTools, for raytracing and grabbing other executors.
var ScriptTools = Java.type('io.github.cottonmc.cotton_scripting.api.ScriptTools');

//sets the block below the runner's feet to a block they specify.
var placeAtFeet = function(context) {
    var arguments = context.getArguments();
    return context.runCommand("/setblock ~ ~-1 ~ " + arguments[0]);
};

//prints the ID and name of the block the runner is looking at.
var waila = function(context) {
    var result = ScriptTools.rayTraceFromLook(context.getCommandSource(), 5);
    context.sendFeedback(result.getBlockId() + ": " + ScriptTools.getTranslatedName(result.getBlockId(), "block"), false)
};
```