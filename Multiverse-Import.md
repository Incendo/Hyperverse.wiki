# Multiverse Import

To Import Multiverse configurations into Hyperverse, start your server with both Multiverse-Core and Hyperverse. You can then use the command `/hv multiverse` and it will import all loaded Multiverse worlds.

If you have automatic world detection enabled, Hypeverse will detect worlds as they are being loaded. This means that it may already have detected your Multiverse worlds. In this case, it will update the configuration files with the data that is transferable. 

Not all Multiverse settings have equivalents in Hyperverse, and they will not be transferred. If we add these (most often, flags) in the future, you can simply re-run the command with Multiverse enabled.

Per-world inventory data, etc, will *not* be transferred, because of the way Hyperverse works. It is highly recommended that you use [PWI](https://www.spigotmc.org/resources/per-world-inventory.4482/) if you are moving from Multiverse-Inventories.