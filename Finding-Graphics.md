Every foreground, background, and object tile used in the game _should_ be referenced somewhere in the ROM via a pointer, so the game knows where to load them from. Finding these pointers is key to replacing the graphics, as they can be changed to re-point to the new, translated graphics once I've inserted them in. There may be additional steps (pointer chains, tables, compression), but pointers are the common part of all the graphical data.

The GBA has no internal file system, so these pointers have to be found manually. Opening the ROM in a hex editor for now won't help much, as that just shows a homogeneous blob of binary data. I use a variety of programs to narrow down pointer locations.

# Background Information

GBA Background (i.e. non-object) data is often stored as separate chunks of binary data: A tileset, a tilemap, and a palette. The tileset has graphical data in chunks of 32 (or 64) bytes, while the tilemap tells the screen how to arrange these chunks. This allows for more compact storage, as the tilemap is able to re-use and flip certain tiles that are displayed in the final image as such.

Generally, there are 2 modes background layers can be in: 4-bit or 8-bit. The number of bits describes how many available colors there are to use in the tileset. The palette is what maps this data to actual colors. With a 4-bit tileset, a total of 16 colors are possible, while an 8-bit tileset allows for 256.

Usually, tileset, tilemap, and palette data are located together. Sometimes, the palette can be re-used for different images, but the tileset and tilemap are almost always unique to each image.

In the GBA, the ROM data is located at offset 0x08000000. That is, all GBA pointers start with "0x08".

# Finding data in VRAM

As an example, I will find the location of the splash screen for the first world in the game, "Kururin Village".

![world1](https://github.com/Dimedime-d/kptranslation/assets/73413313/df0019f4-90cf-49c2-953a-eb5a3888dbf9)

First of all, this screen is shown only **once** per save file, upon entering the world for the first time, so making a save state right before reaching that screen would be advisable.

It doesn't matter too much which GBA emulator you use, as long as it has a way of viewing the different background/object layers, as well as a memory viewer. I use No$GBA debugger as it's most intuitive to me.

Once I reach the splash screen, I pull up the VRAM viewer to inspect the tiles:

![vramview](https://github.com/Dimedime-d/kptranslation/assets/73413313/f33a876c-0ee6-4e39-a188-e30770397aa2)

(The tileset often has more unique data then the tilemap or palette, so that would be my first search target in the ROM)

Note the bit depth. There are clearly more than 16 colors in the splash screen above, so I can infer that an 8-bit tileset is used. The VRAM viewer in No$GBA makes these inferences based on how they're used in the background layers, and sets the bit depth accordingly ("Auto"). If I were to view these tiles in 4-bit mode, I would get a bunch of garbage images for the tiles.

The VRAM viewer also shows the tiles' location in memory. In this case, the tileset data starts at offset 0x06000000. Opening the memory viewer to this offset shows all the binary data for this tileset.

![vram](https://github.com/Dimedime-d/kptranslation/assets/73413313/9c9a7272-ecc9-4c58-83bb-2f4260291086)

As a naive approach, you can search the entire ROM for the hex sequence I highlighted above. Note the uniqueness of the hex sequence to narrow my search; I didn't search for a line of 00's or FF's since they would probably be more common in the ROM. If you're lucky, you can find the data in the ROM directly. But alas, 0 search results were returned. That must mean that there is some compression involved. A more thorough inspection of the data transfer to VRAM is needed, then.

# Code Tracing

So, the naive approach didn't work, so now I go through more complicated steps. This requires a more complex GBA emulator, one that supports debugging, setting breakpoints and the like. Once again, No$GBA is my emulator of choice, but other options include VBA SDL-H or mGBA for command line functionality.

