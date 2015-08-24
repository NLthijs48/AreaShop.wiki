Below is information to learn about setting up individual regions for use with AreaShop. If you are planning to use a lot of regions with AreaShop then read the [Advanced regions setup](https://github.com/NLthijs48/AreaShop/wiki/Advanced-regions-setup) page, which might help you setting up your regions a lot faster.

## Rent signs
First create the region where you want the players to rent it, you do this with WorldGuard.
Select a region with the wooden axe and then type: `/region define <name>`, where `<name>` is 
replaced by the name you want the region to have. Now you have two options: 

1. Add the region without a sign by using the command `/as add rent [region]`. If you specify the region then only that one will be added to AreaShop, if you don't specify it then all regions intersection with your WorldEdit selection will be added (you are still able to link sign(s) to this region later).
2. Add the region by placing a sign (the sign can then be used by players to rent it). If you choose this option then check the details below.

Line # | Content | Explanation
-------|---------|------------
Line 1 | `[rent]` | Static text to identify this as a renting sign (can be changed in the config)
Line 2 | regionname or empt | The name of the region the players can rent here, can be left empty if the sign is inside the region, then the plugin will find the name
Line 3 | timeformat or empty | Optional: The length of renting this region, number[space]identifier, `1 day` for example, check possible identifiers in the table below (identifiers can be changed in the config)
Line 4 | money or empty | Optional: Amount of money they need to pay for 1 length of the timeformat (use a dot and not a comma if you want decimals)

**Left:** Sign as you type it in Minecraft

**Middle:** Sign when succesfully registered and ready to use

**Right:** Sign if a user rented the region

![Rent sign placement](https://cloud.githubusercontent.com/assets/6951068/9451984/2c8eb27c-4ab2-11e5-9fb7-1d0b1494e70a.png)

The sign will be changed to the specification in the config if placed correctly, every line of the sign can be formatted. Also the right/left click actions can be changed with distinction between sneaking/non-sneaking. A configurable list of commands will be executed when one of these events happen. The money is without the currency (so just the number), the part before and after the number can be configured in the config (with Euro symbol support).

Do you not get a confirmation message with an `[AreaShop]` prefix but a message without that prefix instead? Then you probably have a conflicting plugin that tries to detect the same first line on the sign (for example the Essentials buy signs). No worries though, just open the `config.yml` file in the AreaShop folder and change the tags in the `signTags` section to something else that is not used by other plugins. After you did that make sure you use `/as reload` or restart your server.

Check the table below for all the possible identifiers for the timeformat (these are the default identifiers, can be changed in the config).

Unit | Possible identifiers
-----|---------------------
Seconds | s, sec, secs, second, seconds
Minutes | m, min, mins, minute, minutes, minuten, minuut
Hours | h, hour, hours, uur, uren
Months | M, month, months, maanden, maand
Days | d, day, days, dag, dagen
Years | y, year, years, jaar, jaren

#### Using rent signs
The following section assumes a default config.
If you want to rent a region, simply rightclick the sign and you have it. The plugin
gives you a message if you can't rent the region (no permission, no money, etc.)
If you want to rent the region longer, or you want to extend it just rightclick again and the sign will update the expiration date/time.
You can leftclick a sign to check all information about the region.
At the end of your rent the sign will change to ForRent again and someone else can 
come by and rent it. By using the build in commands you can also extend or stop your
rent from anywhere in the same server. If you cancel your rent halfway your renting
period you will get a refund for the unused part. If you sneak-rightclick the sign while the region is rented you will unrent the region.

## Buy signs
First create the region where you want the players to rent it, you do this with WorldGuard.
Select a region with the wooden axe and then type: `/region define <name>`, where `<name>` is 
replaced by the name you want the region to have. Now you have two options: 

1. Add the region without a sign by using the command `/as add buy [region]`. If you specify the region then only that one will be added to AreaShop, if you don't specify it then all regions intersection with your WorldEdit selection will be added.
2. Add the region by placing a sign (the sign can then be used by players to buy it). If you choose this option then check the details below.

Line # | Content | Explanation
-------|---------|------------
Line 1 | `[buy]` | Static text to identify this as a buying sign (can be changed in the config)
Line 2 | regionname or empty | The name of the region the players can buy here, can be left empty if the sign is inside the region, then the plugin will find the name
Line 3 | money or empty | Optional: Amount of money they need to pay for 1 length of the timeformat (use a dot and not a comma if you want decimals)
Line 4 | - | This line does not need to contain anything

**Left:** Sign as you type it in Minecraft

**Middle:** Sign when succesfully registered and ready to use

**Right:** Sign if a user bought the region

![Buy sign placement](https://cloud.githubusercontent.com/assets/6951068/9451985/303cfd70-4ab2-11e5-84ba-bbd2a0d43a1c.png)

#### Using sell signs
The following section assumes a default config.
If you want to buy a region, simply rightclick the sign and you have it. The plugin
gives you a message if you can't buy the region (no permission, no money, etc.)
You can leftclick a sign to check all information about the region.
By using the build-in commands you can stop your
buy from anywhere in the same server. If you sneak-rightclick the sign while the region is rented you will sell the region.

## Adding extra signs to existing regions
There are three ways to add signs to already existing regions: 

1. First place a sign somewhere, then look at the sign from less then 100 blocks away and then execute the command `/as addsign [region] [profile]`. If you don't specify a region the plugin will try to detect inside which region the sign is and use that one. If you don't specify a profile then `default` will be used (check `signProfiles` in `config.yml`) otherwise the specified profile will be set for just this sign.
2. Use the `/as linksigns` command, and then use leftclick while pointing towards a sign to select a sign, and use rightclick while pointing towards a region to select a region. Once both a region and a sign have been selected the sign will be added to the region, and then you can click again for the next one. Use the same command again to exit the sign linking mode.
3. Place a new sign somewhere with the lines specified below:

Line # | Content | Explanation
-------|---------|------------
Line 1 | `[as]` | Static text to identify this as a AreaShop sign (can be changed in the config)
Line 2 | regionname or empty | The name of the region where the sign should connect to, can be left empty if the sign is inside the region, then the plugin will find the name
Line 3 | sign profile or empty | Optional: The profile to use for the sign (check 'signProfiles' in config.yml)
Line 4 | - | This line does not need to contain anything