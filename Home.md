Some mods for [pokered-gbc](https://github.com/dannye/pokered-gbc).

## Mods

### mod-alakazamaniac

Adds a trade NPC to the Celadon hotel who will exchange a Kadabra for an Alakazam.

### mod-lemonade-evolution

Adds the ability to evolve Machoke with the lemonade you can purchase from the vending machines on the roof of the Celadon department store.

### mod-mew-encounters

Adds the ability to attract Mew when you play the PokeFlute in the basement level of the Cinnabar Island secret lab.

## Applying the mods

Pick the mods you want and generate diff patches for the feature branches against the branch you want to build:

```
git diff --no-color --binary master mod-mew-encounters >mod_mew.patch
```

Make sure you're on the branch you want to build (e.g `master`) and apply each diff patch:

```
git apply mod_mew.patch
```

Build the ROM.