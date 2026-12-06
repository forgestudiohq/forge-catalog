# Optional modules

AzerothCore modules are C++ compiled **into** the core, so unlike Eluna scripts
they cannot be installed at runtime: which modules exist is decided when the
server package is built, and what is left to decide on your machine is whether
each one is switched on. Forge Studio reads that state straight from
`configs\modules\*.conf.dist` — this catalog is what puts a name, a description
and a real on/off key next to it.

`catalog.json` (`forge-module-catalog`) describes every module shipped by
[forge-server-ci](https://github.com/forgestudiohq/forge-server-ci), pinned to the
same revision it was built from. Per module:

- `id` — the conf stem, e.g. `transmog` for `configs\modules\transmog.conf`.
  This is what ties an entry to a module found on disk.
- `folder` — its directory in the core tree, e.g. `mod-transmog`.
- `enableKeys` — the conf key(s) that really switch it on. This is the field
  that has to be written by hand: guessing it from the conf goes wrong on real
  modules. AutoBalance ships a deprecated, deliberately blank
  `AutoBalance.enable` and switches on `AutoBalance.Enable.Global`; mod-ah-bot
  has no single switch at all, just a seller and a buyer.
- `recommendedEnabled` — what a fresh install should default to. Everything but
  the Lua engine is off: a module nobody asked for should not start running
  because a package update happened to include it.
- `setup` — the manual step a module needs before it does anything, when it has
  one (an NPC to spawn, an account to point a bot at).

Adding a module means both halves: pin it in forge-server-ci's `modules.json`
so it gets built, and describe it here so it arrives with more than a filename.
