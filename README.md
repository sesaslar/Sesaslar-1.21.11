# Sesaslar-1.21.11name: build
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Dosyalari olustur
        run: |
          mkdir -p src/main/java/benim/hile src/main/resources

          cat > settings.gradle <<'EOF'
          pluginManagement {
              repositories {
                  maven { url = 'https://maven.fabricmc.net/' }
                  mavenCentral()
                  gradlePluginPortal()
              }
          }
          rootProject.name = 'sesas'
          EOF

          cat > build.gradle <<'EOF'
          plugins { id 'net.fabricmc.fabric-loom-remap' version '1.14-SNAPSHOT' }
          version = '1.0'
          dependencies {
              minecraft 'com.mojang:minecraft:1.21.11'
              mappings 'net.fabricmc:yarn:1.21.11+build.4:v2'
              modImplementation 'net.fabricmc:fabric-loader:0.18.4'
              modImplementation 'net.fabricmc.fabric-api:fabric-api:0.141.1+1.21.11'
          }
          java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }
          EOF

          cat > src/main/resources/fabric.mod.json <<'EOF'
          {
            "schemaVersion": 1,
            "id": "sesas",
            "version": "1.0",
            "name": "Sesas",
            "environment": "client",
            "entrypoints": { "client": ["benim.hile.Hile"] },
            "depends": { "minecraft": "1.21.11", "fabric-api": "*" }
          }
          EOF

          cat > src/main/java/benim/hile/Hile.java <<'EOF'
          package benim.hile;

          import net.fabricmc.api.ClientModInitializer;
          import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
          import net.minecraft.client.MinecraftClient;
          import net.minecraft.client.util.InputUtil;
          import net.minecraft.entity.Entity;
          import net.minecraft.entity.mob.Monster;
          import net.minecraft.network.packet.c2s.play.PlayerMoveC2SPacket;
          import net.minecraft.util.Hand;
          import org.lwjgl.glfw.GLFW;

          public class Hile implements ClientModInitializer {
              public static boolean fly, aura;
              private boolean tusBasili, ucuyordu;

              @Override
              public void onInitializeClient() {
                  ClientTickEvents.END_CLIENT_TICK.register(this::tick);
              }

              private void tick(MinecraftClient mc) {
                  boolean tus = InputUtil.isKeyPressed(mc.getWindow(), GLFW.GLFW_KEY_RIGHT_SHIFT);
                  if (tus && !tusBasili && mc.currentScreen == null) mc.setScreen(new Menu());
                  tusBasili = tus;

                  if (mc.player == null || mc.world == null || mc.interactionManager == null) return;

                  var yetenek = mc.player.getAbilities();
                  if (fly) {
                      yetenek.allowFlying = true;
                      ucuyordu = true;
                  } else if (ucuyordu) {
                      if (!mc.player.isCreative() && !mc.player.isSpectator()) {
                          yetenek.allowFlying = false;
                          yetenek.flying = false;
                      }
                      ucuyordu = false;
                  }

                  // dusme hasarini engelle
                  if (fly || mc.player.fallDistance > 2) {
                      mc.player.networkHandler.sendPacket(
                          new PlayerMoveC2SPacket.OnGroundOnly(true, mc.player.horizontalCollision));
                  }

                  if (aura && mc.currentScreen == null && mc.player.getAttackCooldownProgress(0) >= 1) {
                      for (Entity e : mc.world.getEntities()) {
                          if (e instanceof Monster && e.isAlive() && mc.player.squaredDistanceTo(e) < 16) {
                              mc.interactionManager.attackEntity(mc.player, e);
                              mc.player.swingHand(Hand.MAIN_HAND);
                              break;
                          }
                      }
                  }
              }
          }
          EOF

          cat > src/main/java/benim/hile/BaseFinder.java <<'EOF'
          package benim.hile;

          import java.util.ArrayList;
          import java.util.Comparator;
          import net.minecraft.block.entity.*;
          import net.minecraft.client.MinecraftClient;
          import net.minecraft.text.Text;
          import net.minecraft.world.chunk.ChunkStatus;
          import net.minecraft.world.chunk.WorldChunk;

          public class BaseFinder {
              record Sonuc(int x, int z, int puan, int depo, int spawner) {}

              public static void tara(MinecraftClient mc) {
                  if (mc.player == null || mc.world == null) return;
                  var liste = new ArrayList<Sonuc>();
                  var merkez = mc.player.getChunkPos();
                  for (int cx = merkez.x - 16; cx <= merkez.x + 16; cx++) {
                      for (int cz = merkez.z - 16; cz <= merkez.z + 16; cz++) {
                          if (!(mc.world.getChunkManager().getChunk(cx, cz, ChunkStatus.FULL, false) instanceof WorldChunk chunk)) continue;
                          int puan = 0, depo = 0, spawner = 0;
                          for (BlockEntity b : chunk.getBlockEntities().values()) {
                              if (b instanceof ShulkerBoxBlockEntity) { puan += 10; depo++; }
                              else if (b instanceof EnderChestBlockEntity) { puan += 5; depo++; }
                              else if (b instanceof ChestBlockEntity || b instanceof BarrelBlockEntity) { puan += 2; depo++; }
                              else if (b instanceof HopperBlockEntity) { puan += 3; }
                              else if (b instanceof AbstractFurnaceBlockEntity) { puan += 1; }
                              else if (b instanceof MobSpawnerBlockEntity) { puan += 8; spawner++; }
                          }
                          if (puan >= 6) liste.add(new Sonuc(cx * 16 + 8, cz * 16 + 8, puan, depo, spawner));
                      }
                  }
                  liste.sort(Comparator.comparingInt(Sonuc::puan).reversed());
                  if (liste.isEmpty()) mc.player.sendMessage(Text.literal("§c[Sesas] Yakında bir şey bulunamadı"), false);
                  for (var r : liste.subList(0, Math.min(8, liste.size()))) {
                      mc.player.sendMessage(Text.literal("§a[Sesas] X: " + r.x() + " Z: " + r.z()
                          + " §7depo: " + r.depo() + " spawner: " + r.spawner()), false);
                  }
              }
          }
          EOF

          cat > src/main/java/benim/hile/Menu.java <<'EOF'
          package benim.hile;

          import net.minecraft.client.gui.DrawContext;
          import net.minecraft.client.gui.screen.Screen;
          import net.minecraft.client.gui.widget.ButtonWidget;
          import net.minecraft.text.Text;

          public class Menu extends Screen {
              public Menu() { super(Text.literal("Sesas")); }

              @Override
              protected void init() {
                  int x = width / 2 - 70, y = height / 2 - 24;
                  addDrawableChild(ButtonWidget.builder(yazi("Fly", Hile.fly), b -> {
                      Hile.fly = !Hile.fly;
                      b.setMessage(yazi("Fly", Hile.fly));
                  }).dimensions(x, y, 140, 20).build());
                  addDrawableChild(ButtonWidget.builder(yazi("Kill Aura", Hile.aura), b -> {
                      Hile.aura = !Hile.aura;
                      b.setMessage(yazi("Kill Aura", Hile.aura));
                  }).dimensions(x, y + 24, 140, 20).build());
                  addDrawableChild(ButtonWidget.builder(Text.literal("Base Finder"), b -> {
                      BaseFinder.tara(client);
                      close();
                  }).dimensions(x, y + 48, 140, 20).build());
              }

              private static Text yazi(String ad, boolean acik) {
                  return Text.literal(ad + (acik ? ": §aAçık" : ": §cKapalı"));
              }

              @Override
              public void render(DrawContext ctx, int mx, int my, float delta) {
                  super.render(ctx, mx, my, delta);
                  ctx.drawCenteredTextWithShadow(textRenderer, title, width / 2, height / 2 - 42, 0xFFFFFFFF);
              }

              @Override
              public boolean shouldPause() { return false; }
          }
          EOF

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 9.2.1

      - name: Derle
        run: gradle build --no-daemon

      - uses: actions/upload-artifact@v4
        with:
          name: sesas-jar
          
          path: build/libs/*.jar
