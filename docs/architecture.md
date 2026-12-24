# Architecture

`FabricBridge` is the only game-facing class. It is compiled twice, for Minecraft 1.21 (remapped to intermediary names) and for
Minecraft 26 (the game ships with its own names), and both builds are nested in one jar. Fabric Loader starts the one that fits.

Game state is read on the server thread; HTTP, retries, configuration, MOTD proof state, Floodgate lookup and rewards belong to the
vendored core and run on its own thread. UUIDs are used only in memory to ask Floodgate who plays on Bedrock.

`core.lock` binds `core/src` to an immutable core tag, commit and source hash. Gradle and CI both reject a changed tree, so every
platform speaks the same protocol.
