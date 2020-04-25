Hyperverse has a pretty limited set of global configuration options,
as most stuff is done on a per-world basis using flags and game rules.

This page covers the global options, there is a separate wiki page for
flags and game rules.

```hocon
# Whether or not worlds should be automatically imported into Hyperverse on load
import-automatically=true
# Whether or not world spawn chunks should be kept in memory
keep-loaded=false
# Whether or not player locations should be saved to the database, and be used when a player teleports between worlds
persist-locations=true
# Whether or player profile groups are enabled
grouped-inventories=false
# Language code used to resolve translations
# Currently supported: en, sv, de, cn
language-code=en
```

All messages can be configured in the `plugins/Hyperverse/messages_en.conf` file. If you use another language code, then you will need to edit the appropriate file.


### Translation Files
- German (`de`), provided by [@aurorasmiles](https://github.com/aurorasmiles)
- Swedish (`sv`), provided by [@Sauilitired](https://github.com/Sauilitired)
- Traditional Chinese (`cn`), provided by [@md5sha256](https://github.com/md5sha256)