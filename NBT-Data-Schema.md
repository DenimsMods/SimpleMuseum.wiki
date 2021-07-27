Note: This page contains information for the NBT data schema of version 1.4.0 and above. Lower versions are not described here.

---

The museum puppets are highly configurable, and this configuration information must be saved using NBT data. Below are the NBT data values used by the puppets, which can be modified using the usual interface I provide. They can also be modified via vanilla commands (`/data`) or third party utilities.

**Important note: If any of these tags are set to their default value, they will not be saved** in order to improve performance. If you notice that a puppet is missing one or more of these tags, that's because they're set to their default values. Also, by doing this, I can change the defaults in the future and have them apply retroactively.

## Root Tags
The absolute root tag is simply a `TAG_Compound` using the mod's ID, `simplemuseum`. This helps to maintain uniqueness when working with modded NBT data. Vanilla entity data tags are available in their usual locations outside of this compound tag, many of which might be found on the vanilla wiki.

The following root tags can be found under `{simplemuseum:{...}}`
Tag Name | Tag Type | Description
---------|----------|------------
[`SourceManager`](#sourcemanager-compound-data)|`TAG_Compound`|Contains data for the puppet's Source Manager, which manages puppet properties relating to the files that the puppet will use for its model, texture, animations, etc.
[`AnimationManager`](#animationmanager-compound-data)|`TAG_Compound`|Contains data for the puppet's Animation Manager, which manages puppet properties relating to animations. Be sure to define the animations file in the Source Manager first.
[`RenderManager`](#rendermanager-compound-data)|`TAG_Compound`|Contains data for the puppet's Render Manager, which manages puppet properties relating to general rendering. Most properties are very specific and niche, but can be important for certain effects.
[`AudioManager`](#audiomanager-compound-data)|`TAG_Compound`|Contains data for the puppet's Audio Manager, which manages puppet properties relating to sound effects and other audible features.
[`BehaviorManager`](#behaviormanager-compound-data)|`TAG_Compound`|Contains data for the puppet's Behavior Manager, which handles all elements of the puppet that can affect gameplay, such as its physical collision box.

## `SourceManager` Compound Data
The following tags can be found under `{simplemuseum:{SourceManager:{...}}}`
Tag Name | Tag Type | Default Value | Description
---------|----------|---------------|------------
`Model`|`TAG_String`[<sup>[1]</sup>](#fn1)|`simplemuseum:geo/entity/museum_puppet.geo.json`|The location of the model file for the puppet to use.
`Texture`|`TAG_String`[<sup>[1]</sup>](#fn1)|`simplemuseum:textures/entity/museum_puppet.png`|The location of the texture file that will be applied over the puppet's model.
`Animations`|`TAG_String`[<sup>[1]</sup>](#fn1)|`simplemuseum:animations/entity/museum_puppet.animation.json`|The location of the animations file that contains all of the animations for the puppet to perform.

## `AnimationManager` Compound Data
The following tags can be found under `{simplemuseum:{AnimationManager:{...}}}`
Tag Name | Tag Type | Default Value | Description
---------|----------|---------------|------------
`Idle`|`TAG_String`[<sup>[2]</sup>](#fn2)|` `|This animation will play when no other animation is playing.
`Moving`|`TAG_String`[<sup>[2]</sup>](#fn2)|` `|This animation will play when the puppet is moving.
`IdleSneak`|`TAG_String`[<sup>[2]</sup>](#fn2)|` `|This animation will play when the puppet is sneaking and no other animation is playing. *Note: Currently, puppets can only sneak when possessed with CryptMaster!*
`MovingSneak`|`TAG_String`[<sup>[2]</sup>](#fn2)|` `|This animation will play when the puppet is sneaking and moving. *Note: Currently, puppets can only sneak when possessed with CryptMaster!*
`Sprinting`|`TAG_String`[<sup>[2]</sup>](#fn2)|` `|This animation will play when the puppet is sprinting. *Note: Currently, puppets can only sprint when possessed with CryptMaster!*
`Sitting`|`TAG_String`[<sup>[2]</sup>](#fn2)|` `|This animation will play when the puppet is sitting.
`Death`|`TAG_String`[<sup>[2]</sup>](#fn2)|` `|This animation will play when the puppet is killed. *Note: Currently, puppets can only "die" by forcibly setting their health to 0 with commands!*
`DeathLength`|`TAG_Int`|`28`|Determines how long to wait before the puppet turns invisible, in ticks. 20 ticks equals 1 second.

## `RenderManager` Compound Data
The following tags can be found under `{simplemuseum:{RenderManager:{...}}}`
Tag Name | Tag Type | Default Value | Description
---------|----------|---------------|------------
`Scale`|`TAG_Float`|`1.0f`|Determines the rendering scale of the puppet. Will not affect the puppet's physical size or collision bounding box.
`NameplateBehavior`|`TAG_Int`[<sup>[3]</sup>](#fn3)|`0`|Determines how the nameplate should render. `ON_HOVER` is the regular behavior, `ALWAYS` is player-like and always renders, `NEVER` will make it never render.
`IgnoreLighting`|`TAG_Byte`[<sup>[4]</sup>](#fn4)|`0b`|When true, the puppet will appear to be fully lit even in dark areas.
`Flaming`|`TAG_Byte`[<sup>[4]</sup>](#fn4)|`0b`|When true, the puppet will always appear to be on fire.

## `AudioManager` Compound Data
The following tags can be found under `{simplemuseum:{AudioManager:{...}}}`
Tag Name | Tag Type | Default Value | Description
---------|----------|---------------|------------
`Ambient`|`TAG_String`[<sup>[1]</sup>](#fn1)|`simplemuseum:misc/silence`|This sound effect will play at random intervals. Just like how vanilla mobs passively make noises.
`Category`|`TAG_String`[<sup>[5]</sup>](#fn5)|`neutral`|Determines the category for all of the puppet's sounds to play under. Used in the vanilla sound settings to control the volume of different categories.

## `BehaviorManager` Compound Data
The following tags can be found under `{simplemuseum:{BehaviorManager:{...}}}`
Tag Name | Tag Type | Default Value | Description
---------|----------|---------------|------------
`PhysicalSize`|`TAG_List`[<sup>[6]</sup>](#fn6)|`[0.5625f, 2.03125f]`|Determines the physical width and height of the puppet. Used for the collision box and other gameplay logic; doesn't affect its appearance.

**Important Note: The `CustomName` tag can be controlled by the behavior manager, but it's stored using vanilla logic! Use the vanilla tag to configure it as normal.**

---

### Footnotes
<a name="fn1">[<sup>[1]</sup>](#fn1)</a> This is a resource location. Namespace characters must conform to `[a-z0-9_.-]` while path characters must conform to `[a-z0-9/._-]`. Invalid values will be ignored, and the tag will remain unchanged.

<a name="fn2">[<sup>[2]</sup>](#fn2)</a> This is an animation id. It must exist within the `Animations` file defined by the [Source Manager](#sourcemanager-compound-data).

<a name="fn3">[<sup>[3]</sup>](#fn3)</a> This is an integer-indexed `NameplateBehavior` enum. The index mapping is as follows: `0 = ON_HOVER`, `1 = ALWAYS`, and `2 = NEVER`. Invalid values will be ignored, and the tag will remain unchanged.

<a name="fn4">[<sup>[4]</sup>](#fn4)</a> This is a byte-based boolean value. `0b = false` and `1b = true`. All other values will be interpreted as `true` and will be re-saved as `1b`. 

<a name="uhh">[<sup>[5]</sup>](#fn5)</a> This is a named `SoundCategory` enum. Valid values are: `master`, `music`, `record`, `weather`, `block`, `hostile`, `neutral`, `player`, `ambient`, and `voice`. All values are case-sensitive. Invalid values will be ignored, and the tag will remain unchanged.

<a name="uhh">[<sup>[6]</sup>](#fn6)</a> This is an `EntitySize` object serialized as a list of `float`s. All values in the list must be of type `TAG_Float`, and only the first two values in the list will be read.
