AreaShop supports saving regions to a schematic file (the ones from WorldEdit) and restoring them later. This functionality is disabled by default, if you want to enable it change `enableRestore` in default.yml to 'true'. You can enable the setting for a subset of regions by creating a region group and adding the setting to that or adding the setting inside the file of a region (or use `/as setrestore`).

The plugin supports multiple profiles for restoring/saving, normally all regions use the profile called `default`. The `default` profile is set up to save the region to a file `rent-%region%` or `buy-%region%` (with '%region%' being the name of the region) when you create a sign for buying/renting. When a rent is over or if a player sells their region the plugin will restore to this schematic. When you delete a sign for renting/buying it will also restore back to this schematic. You can change these settings in the `schematicProfiles` section in the config.

You can add more profiles by copying the default profile and renaming it to something else. A profile contains 7 events `created`, `deleted`, `rented`, `unrented`, `bought`, `sold` and `resell`, for each of these events you can specify to which file the plugin should save the region and from which file it should restore. Setting a it to `''` will let the plugin do nothing at the event. All region variables listed in the config can be used in the filenames.

Did you already create the regions before you had turned on restoring? In this case the 'created' event already happened, and no schematics have been saved. Therefore restoring will not work if you simply turn it on now. You need to save the schematics manually by triggering them with '/as schemevent <region> created', or change the schematicProfile to save the region when it is rented/bought:
```yaml
schematicProfiles:
  default:
    created:
      save: '%type%-%region%'
      restore: ''
    deleted:
      save: ''
      restore: '%type%-%region%'
    rented:
      save: '%type%-%region%'
      restore: ''
    unrented:
      save: ''
      restore: '%type%-%region%'
    bought:
      save: '%type%-%region%'
      restore: ''
    sold:
      save: ''
      restore: '%type%-%region%'
    resell:
      save: ''
      restore: ''
```