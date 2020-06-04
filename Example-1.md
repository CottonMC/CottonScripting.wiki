# Simple Script Example
```js
var entity = (source.isEntity() ? source.getEntity() : undefined);
var name = entity.getName();
var dim = cotton.getSource().getWorld().getDimension();

cotton.runCommand("tellraw @a \"" + name + " is in the dimension " + dim.getName() + "\"");

/* Upcoming feature in 2.0.0-pre.2
function chatSay(message) {
    cotton.runCommand("tellraw @a \"" + name + " said \\\"" + message +"\\\"\"");
}
*/
```