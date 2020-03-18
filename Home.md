# KubeJS

### What does this mod do?
This mod lets you create scripts in JavaScript language to manage your server, add new blocks and items, change recipes, add custom handlers for quest mods and more!

### How to use it?
Run the game with mod installed once. It should generate kubejs folder in your minecraft directory with example scripts. startup scripts only get run once when the game loads. Those are for registering items, setting up configs etc. Server/data scripts are loaded when you join a world, those are better for things like clearlag, displaying custom login messages and world/player related things in general.

### I don't know JavaScript
There's examples and pre-made scripts on [kubejs.latvian.dev](https://kubejs.latvian.dev/).

### Can I reload scripts?
Yes, use `/reload`. Note: Not everything is reloadable. Some things require you to restart game, some only world, some work on fly.

### How does this mod work?
It uses Nashorn, built-in JavaScript parser to read scripts, shipped with Java 8 and above. There shouldn't be a case where this doesn't exist in your Minecraft, but if that's the case, please report!

### Ok, but what if it.. doesn't work?
You can report issues [here](https://github.com/KubeJS-Mods/KubeJS/issues).

### I have more questions/suggestions!
You can find me on [Discord](https://discord.gg/bPFfH6P), in `#kubejs-and-code` chat channel.

[![](https://discordapp.com/api/guilds/303440391124942858/widget.png?style=banner3)](https://discord.gg/bPFfH6P)

## Events
ID | Cancellable | Type
--- | --- | ---
init | false | Startup
postinit | false | Startup
loaded | false | Startup
command.registry | false | Server Startup
command.run | true | Server
client.init | false | Client Startup
client.debug_info | false | Client
client.logged_in | false | Client
client.logged_out | false | Client
client.tick | false | Client
client.item_tooltip | false | Client
server.load | false | Server Startup
server.unload | false | Server
server.tick | false | Server
server.datapack.first | false | Server Startup
server.datapack.last | false | Server Startup
recipes | false | Server Startup
world.load | false | Server
world.unload | false | Server
world.tick | false | Server
world.explosion.pre | true | Server
world.explosion.post | false | Server
player.logged_in | false | Server
player.logged_out | false | Server
player.tick | false | Server
player.data_from_server.<channel> | true | Client
player.data_from_client.<channel> | true | Server
player.chat | true | Server
player.advancement | false | Server
player.inventory.opened | false | Server
player.inventory.closed | false | Server
player.inventory.changed | false | Server
player.chest.opened | false | Server
player.chest.closed | false | Server
entity.death | true | Server
entity.attack | true | Server
entity.drops | true | Server
entity.check_spawn | true | Server
entity.spawned | true | Server
block.registry | false | Startup
block.missing_mappings | false | Server Startup
block.tags | false | Server Startup
block.right_click | true | Server
block.left_click | true | Server
block.place | true | Server
block.break | true | Server
block.drops | false | Server
item.registry | false | Startup
item.missing_mappings | false | Server Startup
item.tags | false | Server Startup
item.right_click | true | Server
item.right_click_empty | false | Server
item.left_click | false | Server
item.entity_interact | true | Server
item.pickup | true | Server
item.toss | true | Server
item.crafted | false | Server
item.smelted | false | Server
fluid.tags | false | Server Startup
entity_type.tags | false | Server