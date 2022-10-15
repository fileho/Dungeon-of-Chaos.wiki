# Sound System

The `SoundSystem` deals with the playing of audios - it assumes non-looping SFX.

Core public API
* `void PlaySound(SoundSetting)` - plays a sound

It uses a pooling approach of playing the sound - there is a pool of `AudioSource` and we will always find an empty one to use. The search starts from the last used `AudioSource` as it is more likely, that the next `AudioSource` can be also available.

`SoundSystem` has a `static SoundSystem instance` field -> it is expected, that sound effects will be played from many different locations.

All sound effects are stored in the `SoundSystem` and we only need to pass the information on which one to choose. This is achieved using several enums.

## Sound Settings

`SoundSettings` is a class that provides the required parameters to the `SoundSystem`.

Those parameters are
* SoundCatetory - pick a given category (ambient, attack, footstep...)
* Sound - a sound from that category
* Volume
* Priority - there is a limited number of sounds that can play simultaneously - priority allows to replace of the least important

## Sound Categories

The main purpose of `SoundCategory` is to simplify the specification of the sound effect to be played.

The main enum is `SoundCategory` which holds all categories. Then for every category, we have a different enum that holds all the sound effects in that category. There is also a custom property drawer for `SoundSettings` which will show the correct enum for the sound effect based on the selected category. Therefore, the `sound` field in `SoundSettings` is an integer and we are casting it to the correct enum.

Is the `SoundSystem`, there is a different pool for each sound category which allows us to limit the number of concurrent sounds to each of them. This can be useful for example for footsteps that could be overwhelming with multiple enemies. 

