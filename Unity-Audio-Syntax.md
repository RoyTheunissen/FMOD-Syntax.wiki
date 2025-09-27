# Introduction
This project was initially just a wrapper for FMOD, but the `FMOD-Syntax` workflow would also be useful for an audio system that builds on top of Unity's own native audio system.

Because of that, the `FMOD-Syntax` package is in the early stages of being updated to `Audio-Syntax`, which will support both `FMOD Syntax` and `Unity Audio Syntax` solutions.

Here's more information on how `Unity Audio Syntax` works and how its workflow differs from `FMOD Syntax`.

# Setup

There is one unified setup flow for `Audio Syntax`, and it will let you decide whether to use `FMOD Syntax`, `Unity Audio Syntax`, or both.

Access the _Setup Wizard_ via the `Audio Syntax > Setup Wizard` menu.

All of the settings that are relevant to `FMOD Syntax` are relevant to `Unity Audio Syntax` as well and reside in a `AudioSyntaxSettings` Scriptable Object.

`Unity Audio Syntax` also has settings that unique to that system, and some of them are serialized references that need to be accessed at runtime. Because of that, `Unity Audio Syntax` has _its own settings file_ that **must be accessible via the Resources folder**. The _Setup Wizard_ guides you through the process of setting this up.

# General Workflow

- In `Unity Audio Syntax`, you define your Audio Events via `Scriptable Objects`. More info on that in [Defining Audio Events](#defining-audio-events)

- It is up to you to decide how these audio event `Scriptable Objects` are supposed to be loaded. If this is a very small project, like a prototype for example, then it might be fine if all the audio is loaded up front and you can place all the Audio Event configs somewhere inside a `Resources` folder. If you know this is going to be a bigger project then you might want to load specific groups of Audio Event configs at specific times. More on that in [Loading Audio Events via Addressables](#loading-audio-events-via-addressables).

- You can reference Audio Events via an `AudioReference` serialized field and call the `Play` method on them, or you can generate code and play the Audio Event using strongly-typed code, such as `AudioEvents.Player_Jump.Play(transform);`. More on that in [Generating code for accessing Audio Events](#generating-code-for-accessing-audio-events).

- In the case of looping Audio Events, you are expected to cache the return value of a `Play` method (a `Playback` instance), and call `Stop` or `FadeOut` when you are done with it, and `Cleanup` in `OnDestroy` in case the `MonoBehaviour` that owns the loop is suddenly destroyed, such as when the scene is exited.

- You are expected to call `AudioSyntaxSystem.Update` from an `Update` function somewhere, and this will update the system and do things like automatically culling `Playback` instances that have finished.

# Defining Audio Events

There are various types of Audio Events and ways to define them. Let's go over them:

## One-Off Audio Events

TODO

## Looping Audio Events

TODO

## Create Audio Events automatically from Audio Clips

TODO

# Loading Audio Events via Addressables

# Generating code for accessing Audio Events

TODO