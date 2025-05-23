# Configuration
1. this unordered seed list will be replaced by toc as unordered list
{:toc} 

This explains the config-file, saved as `config/remorphed.json5`.

***

## General

### creativeUnlockAll

**Default:** true

*Whether a creative player can morph into every mob.*

### killToUnlock

**Default:** 1

*How many mobs of one type should be killed until the player can morph into it?*

***

### killToUnlockPlayers

**Default:** 2

*works only if [SkinShifter](https://tocraft.dev/projects/skinshifter/) is installed. How many times a player needs to be killed for the killer to morph into it.*

***

### killValue

**Default:** 5

*After unlocking a shape, the player can loose it for morphing into it will remove one kill per (by default) 5 times morphing. Set to 0 to disable.*

***

### playerKillValue

**Default:** 2

***

### autoTransform

**Default:** false

*If true, the player will morph into the mob the player just unlocked.*

***

### lockTransform

**Default:** false

*If true, players can't transform (except via commands and [autoTransform](#autoTransform)).*

***

### unlockFriendlyNormal

**Default:** false

*If true, friendly and neutral mobs must be unlocked with the [legacy unlocking-mechanic from Woodwalkers](https://github.com/ToCraft/woodwalkers-mod/wiki/Getting-Started).*

***

### killToUnlockByType

*This map modifies the [killToUnlock](#killToUnlock) value for specific entity types.*

***

### killValueByType

*This map modifies the [killValue](#killValue) value for specific entity types.*

---

## Menu Customization

### show_variants_by_default

**Default:** false

***

### show_traits_by_default

**Default:** false

***

### entity_size

**Default:** 20

*scale the shapes in the men*

***

### shapes_per_row

**Default:** 6

***

### sort_selected

**Default:** false

*Whether the selected mob shall be displayed as the first mob*

***

### focus_selected

**Default:** true

*Whether the menu should automatically focus on the selected shape*

***

### row_width

**Default:** 330

*The width of the rows in the menu*

***
