# First Steps

Okay, this is going to cover Waluigi, however this works for any character. There are ExModules in the root of the download for BrawlEx + PM. Those are all modules used to make clone characters. For Waluigi, Pyotr made a `ft_pit BX v1.1 [PM MOD].rel`. That is already set up for the Wah, so all you have to do is just copy that into your `pf\module\` folder and rename it `ft_waluigi`. If you are adding a character different from Waluigi, you must do this: Download this [Module Editor](https://www.dropbox.com/s/1phqp4n5ucmn12w/Module%20Editor%203.2.zip) and go to `Section[8]` and click on Memory Viewer. When you do this, you will see a lot of cells. The very top left (the first cell) will be along the lines of 6 `0`s and then 2 other numbers. Those two numbers need to be the clone ID (For example, Waluigi's is `0x60` (the `0x` prefix means that the number is hexadecimal).) The clone ID is what the text says in the file name of the files in the `pf\BrawlEx\any\` folder. For example, Waluigi in the `CosmeticConfig` folder is `Cosmetic60`. When you create the clones, you will need to come up with a Clone ID. Those must be from `0x3F` to `0x63`. Now, you will create those files for the 4 folders in `pf\BrawlEx\`. But first, you must download [this pack](https://www.dropbox.com/s/rqesn2bredpszpf/BrawlEx%20Clone%20Engine%20v2.0.0.0.zip).

# Cosmetics

Okay, so, first, extract that zip to a folder somewhere. Inside, you will find a folder `Config Templates\CosmeticConfig\`. You will find a ton of files in there. Look for the one for the character your clone is based off of. Waluigi, for example, is based on Pit. So, you will grab the Pit template and copy it somewhere. Now, go here and download and extract [HxD](http://mh-nexus.de/en/hxd/), a really great hex editor. Drop in the Pit (or whoever) template file into HxD. Now, you will need to change the first pair of digits on the section `00000010`. For Pit, it will read `16`. This is where you put your ID for the cosmetic slots, such as in the `selcharacter.pac`. For Waluigi, it was predecided as `121`. `121` in hex is `79`. You will replace the `16` with `79`. This means that when you make your cosmetics they will be based on the name `121`. For example, Waluigi's CSPs are in the `char_bust_tex` file as `MenSelchrFace.1211`. In other spots it is just `121` instead of `1211`.

# CSS

You want to take the template from the folder shown earlier and rename it to be `CSSSlot##`, like `CSSSlot60` for Waluigi. Then, you might have to edit the costumes to match the teams and number of costumes etc. This is complicated, so look at [this tutorial](http://smashboards.com/threads/setting-team-costumes-to-different-slots.369875/#post-17656496).

# Slots

Just take the template and rename it to be the clone id you want. That's it. It should be `Slot##`, e.g. `Slot60` for Waluigi.

# Fighters

This is the most complicated one. Personally, I use the [Brawl Ex Config Tool](https://www.dropbox.com/s/r5h1a0d6r5ilw1y/BrawlExConfigUtility%20v1.3a.zip?dl=0), but it is apparently very outdated and not guaranteed to work. With the tool, it is very straightforward. You just rename the character, name the number of costumes, give it basic attributes, etc. I do not currently know how to edit the actual code using HxD.

You will then need to add the cosmetics into the files just like with editing costumes and such. You will then add the character under the name you gave it in the Fighter file into the `pf\fighter\` folder. There is a lot more to be added, and I will add it when I learn lol.