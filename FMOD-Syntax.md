# Introduction

This project was originally just a wrapper for FMOD Syntax, to be able to access events and parameters in a strongly-typed way. It's since evolved to also support the same kind of workflow for Unity's own audio solution.

> [!IMPORTANT]
> `Audio Syntax` is not released yet. This wiki is being updated to prepare for its release.

# Migrating from the original FMOD Syntax package to Audio Syntax

When installing Audio Syntax, non-functional stubs are defined for everything from the old FMOD-Syntax package, so you should not be getting any compile errors when you transition. This is so that the Editor code still compiles and the Setup Wizard / Migration Wizard can then proceed to help you refactor your project to be ready to use Audio Syntax. These should be able to help you upgrade _fully automatically_. If something goes wrong you can consult the changes that need to be made in your project below. Please also create an [issue](../../issues) if this happens.

Please use the Setup Wizard located at `Audio Syntax > Setup Wizard` which will guide you through the process of upgrading to new versions of the package. If necessary it will also open the Migration Wizard which will help you refactor your code.

Here's the most important changes that were made that you should be taking into account

- The namespace was updated from `RoyTheunissen.FMODSyntax` to `RoyTheunissen.AudioSyntax`
- You now need to call `AudioSyntaxSystem.Update` instead of `FMODSyntaxSystem.CullPlaybacks`
- `AudioReference` now returns an `IAudioPlayback` by default instead of an `FmodParameterlessAudioPlayback` (your game code should not be needlessly specific about which underlying system is used, in this case the event is parameterless anyway so it should not matter)
- Generated code files have been renamed. They now use a `.g.cs` suffix to make it clearer that it's generated code, and the file names now match the class names. The old generated files should be automatically deleted for you the next time you generate code.