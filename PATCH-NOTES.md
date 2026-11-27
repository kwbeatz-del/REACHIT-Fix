# REACHIT 1.21.11 crash fix

The original `GameRendererMixin` attempts to modify `double` local variables at STORE instructions in `GameRenderer.updateCrosshairTarget`. The 1.21.11 method does not contain the expected double local variables, so both injections fail with 0 targets.

The existing `PlayerEntityMixin` correctly targets `PlayerEntity.getBlockInteractionRange()` (`method_55754`) and `getEntityInteractionRange()` (`method_55755`), both returning `double`. These are the supported range accessors used by the game. The patched build therefore removes only `GameRendererMixin` from the client mixin list and retains `PlayerEntityMixin`.

A GitHub Actions workflow creates a patched JAR artifact and verifies the ZIP archive and mixin configuration. This is a focused crash fix; in-game behavior still needs to be tested in Minecraft 1.21.11.
