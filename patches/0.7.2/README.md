# Dedicated-server fix for Create Frequency 0.7.2

## Status

The `neoforge-1.21.1` branch of this repository currently contains the 0.5.0
source. The 0.7.2 release on Modrinth/CurseForge was built from source that is
not present in the repository (see also issue #5).

The patch in this directory targets **0.7.2**. It is therefore a reference
patch, not a diff that can be applied to the current 0.5.0 tree. If the 0.7.2
source is published, this can be rebased into a normal code PR.

## Crash

A dedicated NeoForge 1.21.1 server (NeoForge 21.1.264, Create 6.0.10) fails
during mod construction:

```
net.neoforged.fml.ModLoadingException: Loading errors encountered:
  - Create Frequency (create_frequency) has failed to load correctly
    java.lang.NoSuchFieldError: Class dev.ripiters.create_frequency.common.network.FrequencyNetworkHandler
    does not have member field 'java.util.Map CLIENT_NAMES_CACHE'
      at FrequencyNetworkHandler.<clinit>(FrequencyNetworkHandler.java:49)
```

After working around that, the next failure is:

```
java.lang.BootstrapMethodError: java.lang.RuntimeException:
Attempted to load class net/minecraft/client/gui/screens/Screen
for invalid dist DEDICATED_SERVER
  at dev.ripiters.create_frequency.CreateFrequency.<init>(CreateFrequency.java:64)
```

The client starts because both pieces of code are valid on the client dist.

## Root cause

1. `FrequencyNetworkHandler` declares:

   ```java
   @OnlyIn(Dist.CLIENT)
   private static final Map<Integer, String> CLIENT_NAMES_CACHE = new ConcurrentHashMap<>();
   @OnlyIn(Dist.CLIENT)
   private static long lastSyncRequest = 0L;
   ```

   Both fields are initialised by the class initializer. On a dedicated server
   NeoForge's `RuntimeDistCleaner` removes `@OnlyIn(Dist.CLIENT)` fields, so
   `<clinit>` throws `NoSuchFieldError`.

2. `CreateFrequency` registers the config screen from the common mod
   constructor:

   ```java
   modContainer.registerExtensionPoint(
       IConfigScreenFactory.class,
       (container, screen) -> CFConfigScreenHelper.createScreen(modContainer, screen)
   );
   ```

   The lambda's signature and bootstrap reference
   `net.minecraft.client.gui.screens.Screen` and
   `IConfigScreenFactory`. Resolving the `invokedynamic` on a dedicated server
   loads `Screen` and is rejected by the dist cleaner.

## Fix

- Remove `@OnlyIn(Dist.CLIENT)` from `CLIENT_NAMES_CACHE` and
  `lastSyncRequest`. They are plain JVM types and harmless on the server; the
  methods that use them remain client-only (`updateClientCache`,
  `getClientNetworkName`), and `getNetworkName` already checks
  `level.isClientSide()` before calling them.
- Move the config-screen registration into a client-only bouncer,
  `dev.ripiters.create_frequency.client.ClientSetup`, and call it only when
  `FMLEnvironment.dist.isClient()` is true. The common `CreateFrequency` class
  no longer references `Screen` or `IConfigScreenFactory`.

The patch is in `0001-fix-dedicated-server.patch`:

- `CreateFrequency.java`
- `client/ClientSetup.java` (new)
- `common/network/FrequencyNetworkHandler.java`

## Verification

- Original 0.7.2 jar on a dedicated server: reproduced the
  `NoSuchFieldError` and the subsequent `Screen`/`BootstrapMethodError`.
- An equivalent bytecode patch of the released 0.7.2 jar (same two classes)
  starts the same server successfully:

  ```
  [Server thread/INFO] [minecraft/DedicatedServer]: Done (1.917s)! For help, type "help"
  ```

- Only two class entries differ from the original jar; the mod's network
  protocol is unchanged. Clients can keep the unpatched 0.7.2 jar when the
  server uses the patched one.
- The source patch itself has not been compiled against 0.7.2 because the
  0.7.2 source is not available in this repository.

## How to test

1. Apply the patch to the 0.7.2 source tree.
2. Build the NeoForge 1.21.1 jar.
3. Start a dedicated server with Create 6.0.10 and NeoForge 21.1.x.
4. The server should reach `Done (...)` without `NoSuchFieldError` or
   `BootstrapMethodError`.
5. On a client, the config screen must still open from the mod list.

## Note on Create's `linkRange`

This fix does not touch Create's `linkRange`. Create Frequency's own
`infiniteRange` / `crossDimension` options remain the supported way to remove
its distance limit.
