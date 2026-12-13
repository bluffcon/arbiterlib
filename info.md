# ArbiterLib Info

> This is a supplementary quick-start / feature guide.
> For mandatory and voluntary requirements, see the **ArbiterLib Conventions (r1)**.
> Where this file and the Conventions disagree, the Conventions win.

## Reload Messages

Arbiter automatically shuffles reload messages in its pool and shows a random one (among its own 3 native ones). To add your own, append the text JSON to
`arbiterlib:data.reload.messages`:

> `data modify storage arbiterlib:data reload.messages append value [{text:"MY MESSAGE"}]`

> `data modify storage arbiterlib:data reload.messages append value [{text:"Arbiter", color:white}, {text:" - ", color:gray}, {translate:"ui.arbiterlib.my_welcome_message", color: gold}]`

## Custom Blocks

Custom blocks can be registered by having an `item_display` entity with a `data` property like this:

```json
{
    "arbiterlib": {
        "block": {
            "namespace": "arbiterlib",
            "function": "arbiterlib:lib/block/blocks/workbench/spawn",
            "drop_loottable": "arbiterlib:blocks/workbench",
            "id": "workbench"
        }
    }
}
```

The entity must also include the `arbiterlib.block` tag to be detected. Then in your `function` you play the sound, place the block, play your effects. In `drop_loottable` specify the loot table that gives your item.

> See the **Blocks** section of the Conventions (r1) for the full checklist

## Particle Shapes

Arbiter has presets for shapes made out of particles. You need to use a macro with all necessary data to make a shape; the data required is in the function name.

**Considerations:**
- Particle shapes are **EXTREMELY laggy**. They are meant to be played as one-shot effects rather than a constant trail.
- A single command block running the sphere (radius 2) command every tick can increase the server’s MSPT by 8 (a LOT!!!) since it’s running 20000 commands every second.
- The circle shape is rotated with the player and uses `^ ^ ^` coordinates, which is how the sphere shape is generated. You can make sphere-like shapes yourself alongside other curves just by using the circle tool.

## Buttons

Interaction entities that have a tag and some specific `data` that lets them run functions on press. Quick utility that lets you skip the boring part of interactions!

Buttons should have the `arbiterlib.button` tag. Entity data should be formatted like:

> `{arbiterlib:{entity:"button",select_function:"AAAAA",tap_function:"BBBBB"}}`

`select_function` is right click (use). `tap_function` is left click (hit).

## Crafting Recipes

> This is done in Arbiter’s **Workbench**: a utility block made with 2 planks and 2 logs.

Crafting works in 2 parts: making a preview item for the player and then making a real one after they click the craft button. These are done in a separate preview function and a separate crafting function. If you wish to have full control over both the preview and result item, you can do that by making 2 separate functions, but Arbiter has a macro that runs both for you at the same time.

Currently **Alternative Crafting is not implemented**.

Please contribute with code or an issue if you have any problems with the Workbench!

### Adding Crafting for your items

Function tag `#arbiterlib:craft/workbench` will have functions matching all items in the workbench for all 9 slots, which will then branch out and do everything it needs in the macro function.

```js
execute \
if items block ~ ~ ~ container.1 bread \
if items block ~ ~ ~ container.2 bread \
if items block ~ ~ ~ container.3 bread \
\
unless items block ~ ~ ~ container.10 * \
if items block ~ ~ ~ container.11 stick \
unless items block ~ ~ ~ container.12 * \
\
unless items block ~ ~ ~ container.19 * \
if items block ~ ~ ~ container.20 stick \
unless items block ~ ~ ~ container.21 * \
\
run return run function arbiterlib:craft/workbench/craft/macro \
{namespace:"arbiterlib", loottable:"bread_pickaxe",rarity:"common", max_stack: 1, count: 1}
```

> This matches for a pickaxe shape with 3 bread on top.

- **`loottable` points to `<namespace>:crafts/<loottable>`**
- `rarity` is the rarity of the item as a component
- `max_stack` is the allowed stacking for this item when crafting, not necessarily the stack limit
- To supply output count you need both `count` and a `set_count` loot function

Alternatively, to make a simple vanilla item without a loot table:

```js
...
run return run function arbiterlib:craft/workbench/craft/macro_vanilla_output \
{namespace:"minecraft", item:"gunpowder", translation:"item.minecraft.gunpowder", model:"gunpowder", max_stack:64, count:1}
```

That’s all. You can also skip the macro function and do your own thing! You can have separate preview and craft functions with different loot tables (make sure the `custom_data` still matches up between them). The function call format is the same, except:

- Call `arbiterlib:craft/workbench/craft/found` for displaying the preview.
- Call `arbiterlib:craft/workbench/craft/button/make` for the crafting output.

Both take the same macro arguments. Please make sure both are present once! If you have a separate preview and craft for this item, please don’t include the macro!

> See the **Crafting** section of the Conventions (r1) for full mandatory/voluntary requirements