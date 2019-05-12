Below is a sample script I use for testing. It will be updated as more tools are added. Found as the `data/cotton/scripts/test.js` file in a data pack.

```js
//loads the Java class for ScriptTools, for raytracing and grabbing other executors.
var ScriptTools = Java.type('io.github.cottonmc.cotton_scripting.api.ScriptTools');

//loads the Java class for Scorebase, for persistent data storage
var WorldStorage = Java.type('io.github.cottonmc.cotton_scripting.api.WorldStorage');

//prints "Hello world!" to the console whenever the script, or a function in the script, is run.
print('Hello world!');

//all scripts are passed a CottonScriptContext on eval as "cotton_context",
//and a fresh copy for any function calls in case the script-local version is modified.
//this prints to the console how many times this script has been run in the world's history,
//then saves the new number back to world storage.
var runs = WorldStorage.getGlobalValue(cotton_context.getCommandWorld(), "cotton:test_script_runs");
print("This script has been run " + runs + " time(s)!");
runs++;
WorldStorage.setGlobalValue(cotton_context.getCommandWorld(), "cotton:test_script_runs", runs);

//sets the block below the runner's feet to a block they specify.
var placeAtFeet = function(context) {
    var arguments = context.getArguments();
    return context.runCommand("/setblock ~ ~-1 ~ " + arguments[0]);
};

//prints the ID and name of the block the runner is looking at.
//also sets the "lastSeenBlock" entity value for the runner to the ID of the block.
var waila = function(context) {
    var result = ScriptTools.rayTraceFromLook(context.getCommandSource(), 5);
    WorldStorage.setEntityValue(context.getCommandSource(), "cotton:last_seen_block", result.getBlockId());
    context.sendFeedback(result.getBlockId() + ": " + ScriptTools.getTranslatedName(result.getBlockId(), "block"), false)
};

//also known as "what did I look at"
//reads the "lastSeenBlock" entity value for the runner and prints the ID and name.
var wdila = function(context) {
    var lastLook = WorldStorage.getEntityValue(context.getCommandSource(), "cotton:last_seen_block");
    if (lastLook === 0) context.sendFeedback("Never looked at anything!", false);
    else context.sendFeedback(lastLook + ": " + ScriptTools.getTranslatedName(lastLook, "block"), false)
};
```