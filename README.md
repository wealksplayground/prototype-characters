# Prototype Characters

Four characters with their skeleton, ready to animate, for Unity, Unreal Engine and any program that opens FBX files. Free,
also for commercial games.

<!-- Only in the repository -->
![The four characters](Images/Characters.png)
<!-- End of only in the repository -->

---

## What it contains

Wealkxon and Wealkxan, each one in two styles:

| Height | Realistic | Stylized |
|---|---|---|
| Wealkxon | 1.91 m | 1.44 m |
| Wealkxan | 1.81 m | 1.37 m |

- **A complete human skeleton**, with all the fingers, in T-pose.
- **About 12,500 triangles** each, with three materials without textures: bone, carbon and red. Change a color, and it
  changes in the whole character. In Unreal, it changes in the four, because they share the materials.
- **Without animations**, because they work with those of other packs: in Unity they are **Humanoid**, and Unreal adapts to
  them [the animations of its mannequin](#unreal-engine).
- **Without a face**: they wear a helmet, so they have no expressions.

---

## Download

| For | File |
|---|---|
| Unity | [PrototypeCharacters-Unity.unitypackage](https://github.com/wealksplayground/prototype-characters/releases/latest/download/PrototypeCharacters-Unity.unitypackage) |
| Unreal Engine | [PrototypeCharacters-Unreal.zip](https://github.com/wealksplayground/prototype-characters/releases/latest/download/PrototypeCharacters-Unreal.zip) |
| Blender, Godot and other programs | [PrototypeCharacters-FBX.zip](https://github.com/wealksplayground/prototype-characters/releases/latest/download/PrototypeCharacters-FBX.zip) |

---

## Installation

### Unity

You need Unity 6000.3 or later, in a project with the Universal Render Pipeline (URP).

1. Select **Assets > Import Package > Custom Package...** and choose the file. In Unity 6000.7 the menu is
   **Assets > Import Asset Package...**.
2. Select **Import**.

Each character has its folder in `Assets/Wealk's Playground/Characters`. Drag its model to the scene. To animate it, give an
**Animator Controller** to its **Animator**, with any animation whose type is **Humanoid**.

### Unreal Engine

You need Unreal Engine 5.9.

1. Close the editor.
2. Extract the ZIP in the `Content` folder of your project, so that you have `Content/PrototypeCharacters`.
3. Open the project.

To use one in the Blueprint of your character, select its component **Mesh** and set:

| Property | Value |
|---|---|
| **Skeletal Mesh Asset** | `SKM_Wealkxon`, or another from `Meshes` |
| **Location** | `0, 0, -88`: minus the **Capsule Half Height** of the character |
| **Rotation** | `0, 0, -90` |

To use the animations of another skeleton, such as the Unreal mannequin:

1. In the Content Browser, right-click the animations and select **Retarget Animations**.
2. In **Target Skeletal Mesh**, choose the character.
3. Select the animations in the list, and then **Export Animations**. Choose the folder: Unreal saves in it a copy of them
   for the character.

### Blender and other programs

Extract the ZIP and import the FBX of each character. It has the skeleton, with 60 bones, and the body in 17 parts, such as
the helmet, the gloves and the boots.

---

## License

[Creative Commons Attribution 4.0](LICENSE.txt). You can use the characters, change them and share them, also in commercial
games. In exchange, name the author in the credits of your game, in its store page or in its README. This is enough:

```text
"Prototype Characters" by Wealk's Playground (https://wealksplayground.com)
License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
```

If you change them, say so too: for example, "modified by" and your name.

**The icon of Wealk's Playground**, on their chest and on their back, is not under this license. You can leave it on the
characters, but do not use it for anything else. To remove it in Unity or in the FBX file, delete or hide the two parts whose
names end in `Logo_Chest` and `Logo_Back`. In Unreal the character is a single model: to remove them, delete the two parts
in the FBX file with a modeling program, such as Blender.

Questions and problems: [issues](https://github.com/wealksplayground/prototype-characters/issues). Made by
[Wealk's Playground](https://wealksplayground.com).

Prototype Characters is not sponsored by or affiliated with Unity Technologies, Epic Games, Inc. or their affiliates.
Unity is a trademark or registered trademark of Unity Technologies or its affiliates in the U.S. and elsewhere. Unreal
is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.
