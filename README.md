<h1 align="center">Moho Pro 14 - 2D Vector Animation and Rigging Software for Windows 10/11</h1>

<p align="center"><i>Moho Pro 14 is a 2D animation suite built around vector drawing and bone-based character rigging. Independent animators, motion designers, and small studios use it to build reusable characters and animate them without redrawing every frame.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0a7ea4?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Moho Pro 14 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://dedisari.github.io/moho-pro-14/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Moho Pro 14

Moho Pro 14 is a 2D vector animation and rigging program from Lost Marble, the studio behind the long-running Moho line. Unlike frame-by-frame animation tools that treat each drawing as a standalone image, it lets you build a character once as editable vector shapes, attach those shapes to a skeleton, and then pose the skeleton to produce motion. That structure is what separates it from general-purpose illustration apps and from timeline-only compositors.

The program was built for people who need to produce character animation on a single Windows machine without a full studio pipeline. It reads and writes its own Moho project files, imports vector artwork from SVG and Adobe Illustrator, works with bitmap layers and image sequences, and exports to video, image sequences, and PNG with alpha. On a typical desktop it sits alongside a drawing tablet and a video editor, handling the animation stage while other tools cover illustration and final assembly.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 16 GB |
| GPU | OpenGL 2.0 capable | Dedicated GPU with OpenGL 3.3 support |
| Storage | 1 GB free space | 5 GB free space on an SSD |
| Display | 1280 x 800 | 1920 x 1080 or higher, pen tablet supported |

## What It Does

* Draws and edits vector shapes with point-level control over curves, fills, and strokes.
* Builds skeletons of connected bones and binds vector or bitmap layers to them for posing.
* Deforms artwork with smart warp and bone dynamics so hair, cloth, and tails react to motion.
* Animates on a frame-based timeline with keyframes, interpolation modes, and onion skinning.
* Switches between vector rigs and hand-drawn frame-by-frame cels inside the same project.
* Imports SVG, Adobe Illustrator, and bitmap files and exports video, image sequences, and PNG.
* Previews animation in real time in the workspace viewport before rendering.

## Why It's Useful

If you have ever tried to animate a character in a general illustration program, you know the problem: every new pose means redrawing the whole figure, and small changes cascade into hours of rework. Moho Pro 14 solves that by separating the drawing from the motion. You invest time once in a clean rig, then reuse it across scenes, camera angles, and episodes.

Bone dynamics and smart warp handle the secondary motion that is tedious to key by hand. A cape that trails behind a running character or a ponytail that swings on a turn can be set up as a physics-driven relationship rather than dozens of manually placed keyframes. For a solo animator on a deadline, that difference is often the line between finishing a short and abandoning it.

The program also fits neatly next to existing tools. If you already draw in Illustrator or Clip Studio Paint, you can import those vectors and rig them in Moho rather than starting over. If you edit in Premiere or DaVinci Resolve, exporting an image sequence with alpha gives you clean plates to composite. It handles the animation layer without demanding that you abandon the rest of your setup.

## Getting Started

1. Download the installer from the official Lost Marble page and run it, accepting the default install location.
2. Launch Moho Pro 14 and open Edit > Preferences to set your autosave interval and default project folder.
3. Create a new project and choose a canvas size and frame rate that match your target output.
4. Draw a simple shape with the Add Point tool, then add a two-bone skeleton and bind the shape to it.
5. Switch to the Manipulate Bones tool, drag the bone at frame 24, and press Play to confirm the shape follows.
6. Save the project, then use File > Export Animation to render a short test clip and verify the output looks correct.

## Common Tasks

**Rig a character for the first time.** Import your vector character with File > Import, then use the Add Bone tool to build a spine and limbs from the root outward. Select the layers and choose Bind Layer to attach them, and use Manipulate Bones to test each joint before animating.

**Add secondary motion to hair or cloth.** Select the bone chain driving the hair, open the Bone Constraints panel, and enable Bone Dynamics. Adjust the spring and damping values, then scrub the timeline to see the chain react to the parent bone's motion.

**Animate a walk cycle.** Set keyframes at the contact, down, passing, and up poses across a 12 or 24 frame span, then copy the cycle and paste it along the timeline for a looping walk. Use the Graph Editor to smooth the interpolation between poses.

**Export a scene with transparency.** Open File > Export Animation, choose PNG Sequence as the format, and enable the alpha channel. Render the range, then import the numbered frames into your video editor as an image sequence.

## FAQ

### Does Moho Pro 14 support bone physics for hair and clothing?

Yes. Bone Dynamics lets you assign spring and damping behavior to any bone chain, so secondary elements react to the motion of their parent bones without manual keyframes.

### Can I import artwork drawn in Adobe Illustrator?

Moho Pro 14 imports SVG and Adobe Illustrator files as editable vector layers. Fills and strokes are preserved, and you can bind the imported shapes to a skeleton the same way as native drawings.

### What export formats are available for finished animation?

The program exports to common video formats, PNG and JPEG image sequences with optional alpha, and layered PSD for compositing. You can also render individual frames for stills.

### Is a drawing tablet required to use Moho Pro 14?

No, a mouse works for rigging and keyframing, but a pen tablet makes vector drawing and point editing considerably more comfortable. Most users pair the software with a basic tablet.

## Notes

Moho Pro is a commercial product of Lost Marble. Windows is a trademark of Microsoft Corporation. All other product names are the property of their respective owners.