# EHU VR Demo — Godot XR Workshop Session 1

This repository contains the VR demo project used during **Godot VR and AR Workshop — EHU — Session 1**, a live presentation by **Bastiaan Olij** for students at the Faculty of Informatics, University of the Basque Country (EHU).

The aim of this README is not only to explain how to run the project, but also to help students who are new to Godot understand the most important **XR concepts**, **Godot nodes**, and **project structure** used in the demo.

## Related material

- Workshop recording: <https://www.youtube.com/watch?v=RiXEcvSVeyI>
- Original project shared by Bastiaan Olij: <https://codeberg.org/BastiaanOlij/ehu-vr-demo>
- Support slides: <https://docs.google.com/presentation/d/15NEqwhqVFMUNl5RsjStFp6kUbikYUdA2wMFCvDFjXgg>
- Godot XR Tools documentation: <https://godotvr.github.io/godot-xr-tools/>
- Godot XR setup documentation: <https://docs.godotengine.org/en/stable/tutorials/xr/setting_up_xr.html>

## What students should learn from this project

After studying this demo, students should be able to:

1. Understand the basic node tree of a Godot XR scene.
2. Explain the difference between the XR origin, headset camera, and controllers.
3. Recognize how Godot XR Tools adds ready-made VR behaviour such as movement, grabbing, pointer interaction, and pickable objects.
4. Inspect a Godot scene and identify which nodes are responsible for the player, world, interaction, physics, and UI.
5. Modify or extend the demo with simple objects, interactions, and scenes.

## Requirements

The exact version should be checked in `project.godot` and in the original repository.

Typical requirements for this type of project are:

- Godot 4.x with OpenXR support.
- A VR headset or OpenXR-compatible runtime.
- Godot XR Tools installed or included in `addons/godot-xr-tools/`.
- OpenXR enabled in `Project Settings > XR > OpenXR`.
- XR shaders enabled in `Project Settings > XR > Shaders`.

For standalone headset deployment, such as Meta Quest or other Android-based headsets, Android export setup is also required.

## How to run the project

Clone the repository:

```bash
git clone https://codeberg.org/BastiaanOlij/ehu-vr-demo.git
```

Open the project in Godot:

1. Open Godot Project Manager.
2. Click **Import**.
3. Select the project folder and choose `project.godot`.
4. Open the project.
5. Check that the XR-related plugins and settings are enabled.
6. Run the main scene.

If the project does not start in VR, check the troubleshooting section below.

## Beginner project tour

The exact file names may change, but a Godot XR project usually has the following structure:

| Path or file | What it usually contains | Why students should inspect it |
| --- | --- | --- |
| `project.godot` | Global project settings, enabled plugins, input/action settings | Shows which features the project enables |
| `openxr_action_map.tres` | OpenXR actions and controller bindings | Explains how controller buttons become game actions |
| `addons/godot-xr-tools/` | Godot XR Tools scenes, scripts, and helper resources | Contains the reusable VR toolkit used by the demo |
| `scenes/` or main `.tscn` files | Main world, player rig, objects, and UI scenes | Best place to study the scene/node tree |
| `assets/` | Meshes, materials, textures, sounds | Contains visual/audio content used in the demo |
| `.gd` scripts | GDScript logic | Shows how behaviour is attached to nodes |

## Key Godot concepts used in the demo

### Node

A **node** is the basic building block in Godot. A light, camera, mesh, physics body, script holder, or controller can all be nodes.

### Scene

A **scene** is a saved tree of nodes. Scenes can be reused inside other scenes. For example, a VR player can be one scene, a pickable object can be another scene, and the level can instance both.

### Node tree

Godot projects are organized as parent-child relationships. In XR, this is especially important because some nodes must be children of the XR origin to receive correct tracking transforms.

### Resource

A **resource** is reusable data, such as a material, action map, mesh, or configuration file. The OpenXR action map is usually a resource.

### Signal

A **signal** is Godot’s event system. For example, a pickable object can emit a signal when it is picked up, dropped, or interacted with.

## Key XR node tree

A minimal Godot XR scene usually contains this structure:

```text
Main / World
└── XROrigin3D
    ├── XRCamera3D## License

This project is shared under an MIT license.
Note that 3rd party assets include their own licenses.
These license files can be found in the assets subfolders.

## Screenshots

![Screenshot](screenshots/screenshot01.png)
    ├── LeftHand / XRController3D
    └── RightHand / XRController3D
```

In projects using Godot XR Tools, this basic structure is extended with player body, hand, movement, and interaction nodes.

## Important nodes and what they do

| Node or scene | Beginner explanation | What to inspect |
| --- | --- | --- |
| `XROrigin3D` | Connects the real tracking space to the virtual world. Movement systems usually move this node or a body related to it. | Position, children, movement providers |
| `XRCamera3D` | Represents the VR headset. It is controlled by headset tracking, not by normal keyboard/mouse camera code. | Make sure it is a child of `XROrigin3D` |
| `XRController3D` | Represents a tracked hand/controller. Usually there is one for the left hand and one for the right hand. | Tracker names, input actions, child functions |
| `XRToolsPlayerBody` | XR Tools helper that estimates the player body and handles movement/collision. | Collision layers, body radius, height settings |
| Movement provider nodes | Add locomotion such as direct movement, teleport, turning, climbing, or other movement modes. | Which providers are enabled and which controller actions they use |
| `XRToolsFunctionPickup` | Lets a controller grab/pick up compatible objects. | Grab distance, pickup action, collision mask |
| `XRToolsFunctionPointer` | Adds a laser pointer for UI or object interaction. | Active button action, collision mask, laser settings |
| `XRToolsPickable` | Makes an object grabbable in VR. Usually built on top of `RigidBody3D`. | Collision layer, collision mask, release mode, grab points |
| `XRToolsGrabPoint` | Defines how an object aligns with the hand when held. | Position/orientation relative to the object |
| `XRToolsSnapZone` | A socket/slot where pickable objects can be placed and removed. | Grab distance, snap filters, collision settings |
| `Viewport2Din3D` | Displays a 2D Godot UI inside the 3D/VR world. | Assigned 2D scene, size, pointer interaction |
| `StaticBody3D` | A non-moving collider, often used for floors, walls, or objects that block movement. | Collision shape and physics layer |
| `RigidBody3D` | A physics object affected by forces and collisions. Pickable objects usually use this. | Mass, collision shape, freeze mode, layers |
| `CollisionShape3D` | Defines the physical shape used by physics. A mesh alone does not create collision. | Shape type, size, position |
| `MeshInstance3D` | Displays a 3D model. It is visual only unless combined with collision nodes. | Mesh and material |
| `WorldEnvironment` | Controls background, sky, fog, exposure, and environmental lighting. | Sky/environment settings |
| `DirectionalLight3D` | Simulates sunlight or a large directional light source. | Direction, intensity, shadows |

## Workshop watch guide

The table below is meant to help students watch the recording actively. Add exact timestamps after reviewing the YouTube recording once.

| Recording section | Key idea | Godot/Godot XR items to look for |
| --- | --- | --- |
| Opening and context | Why the workshop is about Godot, XR, and education | Project goal, original repository, support slides |
| Godot overview | Godot uses nodes, scenes, reusable resources, and scripts | Scene tree, Inspector, FileSystem dock, `.tscn`, `.gd`, `.tres` |
| Godot and XR overview | Godot exposes core XR nodes, while toolkits provide ready-made behaviour | `XRServer`, OpenXR, `XROrigin3D`, `XRCamera3D`, `XRController3D` |
| Starting the VR application | The project must initialize XR and send the main viewport to the headset | `XRServer.find_interface("OpenXR")`, `get_viewport().use_xr = true` |
| Building the XR player | The headset and controllers must be children of the origin | `XROrigin3D`, `XRCamera3D`, left/right `XRController3D` |
| Adding XR Tools | XR Tools provides reusable VR components | `addons/godot-xr-tools/`, `start_xr.tscn`, player body, movement providers |
| Movement | In VR, movement affects comfort; teleport and snap-turn are common safe defaults | Teleport, direct movement, turn provider, physics ticks |
| Hand/controller interaction | Controller nodes can receive child function nodes | Pickup function, pointer function, hand models |
| Pickable objects | A grabbable object needs physics, collision, and XR Tools pickable logic | `RigidBody3D`, `CollisionShape3D`, `XRToolsPickable`, grab points |
| Physics layers | Correct collision layers prevent bugs such as held objects pushing the player away | Collision layer, collision mask, picked-up layer |
| UI in VR | 2D UI can be rendered into 3D and interacted with using a pointer | `Viewport2Din3D`, `XRToolsFunctionPointer`, Control nodes |
| Final review / Q&A | Connect the demo back to general XR project design | What is reusable? What can students modify? |

## Key point 1: what moves in VR?

For beginners, this is one of the most important ideas:

- The **headset** controls `XRCamera3D`.
- The **controllers** control `XRController3D` nodes.
- The **game** should normally move the XR origin or XR player body, not manually move the camera.
- The `XROrigin3D` maps the player’s physical play area into the virtual world.

This is why the camera and controllers should be direct children of the XR origin.

# Key point 2: Godot core XR nodes vs Godot XR Tools

Godot core XR nodes provide tracking and rendering support:

```text
XROrigin3D
XRCamera3D
XRController3D
XRServer / XRInterface
```

Godot XR Tools adds practical VR behaviour:

```text
Player body
Movement providers
Pickup/grab functions
Pointer interaction
Pickable objects
Grab points
Snap zones
2D UI in 3D
```

A useful way to think about it:

> Godot tells you where the headset and controllers are. Godot XR Tools helps turn that tracking data into a playable VR experience.

## Controls

The exact controls depend on the OpenXR action map included in the project. Inspect `openxr_action_map.tres` to confirm the bindings.

Typical XR Tools-style controls are:

| Action | Typical control |
| --- | --- |
| Move | Left thumbstick |
| Turn / snap turn | Right thumbstick |
| Grab object | Grip button |
| Use held object / click UI | Trigger or action button |
| Point at UI | Controller ray / laser pointer |

## Exercises for students

### 1. Identify the XR rig

Open the main scene and find:

- `XROrigin3D`
- `XRCamera3D`
- Left controller
- Right controller
- Movement or interaction nodes under the controllers

Explain what each one represents in the real world.

### 2. Add a simple pickable cube

Create a cube that can be grabbed:

1. Add a `RigidBody3D`.
2. Add a `CollisionShape3D`.
3. Add a `MeshInstance3D` with a box mesh.
4. Add or inherit the XR Tools pickable script/scene.
5. Configure collision layer and collision mask.
6. Test grabbing it in VR.

### 3. Inspect the action map

Open `openxr_action_map.tres` and answer:

- Which action is used for grabbing?
- Which action is used for movement?
- Which action is used for turning?
- Are the bindings headset-specific or generic OpenXR actions?

### 4. Modify locomotion

Try disabling one movement provider and enabling another. Compare comfort and usability.

Suggested questions:

- Is teleport more comfortable than smooth movement?
- Does snap turning feel better than smooth turning?
- What happens if physics ticks are too low?

### 5. Create a 2D UI in VR

Create a simple Godot `Control` scene with a button, then render it in 3D using `Viewport2Din3D` and interact with it using the pointer function.

## Common beginner mistakes

| Problem | Likely cause | Fix |
| --- | --- | --- |
| The scene runs on the monitor but not in the headset | OpenXR is not enabled or the runtime is not active | Enable OpenXR, restart Godot, check headset/runtime |
| Camera does not follow headset | Wrong node tree | Make `XRCamera3D` a child of `XROrigin3D` |
| Controllers do not track | Controller nodes are missing or misconfigured | Check `XRController3D` tracker settings and action map |
| Object cannot be grabbed | Missing pickable script/scene or collision mismatch | Check `XRToolsPickable`, collision shape, pickup collision mask |
| Held object pushes the player away | Held object collides with the player body | Use a picked-up layer that does not collide with the player |
| UI pointer does nothing | Pointer collision mask or UI setup is wrong | Check `XRToolsFunctionPointer`, `Viewport2Din3D`, and collision layer |
| VR feels choppy | VSync/physics/render settings are wrong | Disable VSync for XR and increase physics tick rate if needed |

## Suggested study order

For students new to Godot, do not start by reading every script. Use this order instead:

1. Run the demo and experience the interactions.
2. Open the main scene and understand the node tree.
3. Find the XR origin, camera, and controllers.
4. Inspect controller child nodes: pickup, pointer, hands, movement.
5. Inspect one pickable object.
6. Inspect the OpenXR action map.
7. Modify a small object or setting and test again.
8. Only then read the scripts.

## Glossary

| Term | Meaning |
| --- | --- |
| XR | Extended Reality. Umbrella term for VR, AR, and MR. |
| VR | Virtual Reality. The user is immersed in a virtual environment. |
| AR | Augmented Reality. Digital content is added to the real world. |
| OpenXR | Standard API used by Godot to communicate with XR runtimes and devices. |
| XR runtime | Software that connects the app to a headset platform, such as SteamVR, Meta, Monado, or another OpenXR runtime. |
| HMD | Head-Mounted Display, meaning the VR headset. |
| Tracking space | The real physical area tracked by the headset. |
| XR origin | The node that maps physical tracking space into the virtual world. |
| Action map | A resource that maps controller inputs to abstract actions like grab, trigger, or move. |
| Collision layer | The physics category an object belongs to. |
| Collision mask | Which physics categories an object checks collisions against. |

## Credits

Workshop and original demo project by **Bastiaan Olij**.

Created for the **Godot VR and AR Workshop** at the Faculty of Informatics, University of the Basque Country (EHU), organized through the MURGILDU 3D Graphics Laboratory.

Please check the original repository for the authoritative license and asset attribution before redistributing or modifying the project.

## License

This project is shared under an MIT license.
Note that 3rd party assets include their own licenses.
These license files can be found in the assets subfolders.

## Screenshots

![Screenshot](screenshots/screenshot01.png)
