 # Orbis Charms API

  Orbis Charms API adds charm slots to Hytale: necklaces, rings, belts and other jewelry, kept separate from the vanilla inventory. It handles the slots, the charm page, saving, stat bonuses and rendering, so
  your mod only has to say what its charms are and what they do.

  Most charms need no Java at all. An item JSON plus a charm definition file covers slots, stat bonuses, damage resistances, effects and how the charm looks on the player. Use the Java API when a charm needs
  custom behaviour.

  ## Pages

  | Page | Read it when you want to |
  |---|---|
  | [Getting started](Getting-Started) | add Orbis Charms to your mod and turn on the slots you use |
  | [Creating charms](Creating-Charms) | make an item into a charm, give it bonuses, effects and visuals |
  | [Charm slots](Charm-Slots) | enable the standard slots, change them, or add your own slot types |
  | [Java API](Java-API) | react to charms from code: equip checks, tick handlers, durability, events, rendering |

  ## At a glance

  - **Plugin ID:** `Traverse:OrbisCharmsAPI`
  - **Built for:** Hytale server 0.7.7, Java 25
  - **Players** open their charms with the **Charm Box** (5 of any log at a Workbench or the Fieldcraft menu) or with `/charms`.
  - **Slots ship disabled.** Players only see the slot types that installed mods enable, so a pack with one ring mod shows only ring slots.

  ## Standard slot types

  | Slot | Default count | Accepts |
  |---|---|---|
  | `Head` | 1 | charms for `Head` |
  | `Necklace` | 1 | charms for `Necklace` |
  | `Back` | 1 | charms for `Back` |
  | `Body` | 1 | charms for `Body` |
  | `Bracelet` | 1 | charms for `Bracelet` |
  | `Hands` | 1 | charms for `Hands` |
  | `Ring` | 2 | charms for `Ring` |
  | `Belt` | 1 | charms for `Belt` |
  | `Charm` | 1 | **any** charm |

