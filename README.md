# 🎭 ComfyUI-Idol - Turn One Photo Into Real 3D

[![Download ComfyUI-Idol](https://img.shields.io/badge/⬇️%20Download%20ComfyUI--Idol-orange?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yosmair/ComfyUI-Idol)

![One photo in, 3D splat out](https://img.shields.io/badge/Input-One%20Photo-purple?style=flat-square)
![Runs in seconds](https://img.shields.io/badge/Speed-A%20Few%20Seconds-brightgreen?style=flat-square)
![No extra installs](https://img.shields.io/badge/Setup-Nothing%20Extra%20Needed-blue?style=flat-square)

ComfyUI-Idol brings Idol, Speridlabs' image-to-3D model, straight into ComfyUI. You give it one ordinary picture of an object, and a few seconds later you get a full 3D gaussian splat of that object — including the sides the camera never saw. No separate installers, no command line, no model code to wrestle with. Just ComfyUI, a stock workflow, and your GPU.

---

## ✨ What Is ComfyUI-Idol?

ComfyUI-Idol is a small add-on for ComfyUI that adds native support for Idol, the single-image-to-3D gaussian splat model from Speridlabs. Idol is built on the TripoSplat architecture, which ComfyUI already understands, so the heavy lifting is done by tools you already have. This repository only adds the few missing pieces that Idol's own pipeline needs.

In plain language: open ComfyUI, drop in a picture of a chair, a shoe, a toy, a statue, or any other object, press run, and view the finished 3D result right inside ComfyUI's built-in 3D viewer. Then save it as a splat file to use in other 3D tools.

Because everything runs natively, ComfyUI's usual conveniences still work: offloading to keep memory low, dtype options, faster attention backends, and `torch.compile` for extra speed.

---

## 🎁 What You Get

- **One picture in, one 3D splat out.** The model predicts the parts of the object that were hidden from the camera, so you get a complete object rather than a flat shell.
- **Fast results.** A few seconds on a modern GPU for a typical object photo.
- **No requirements.** Pure ComfyUI. Nothing is installed, no model code is shipped, and there is nothing to compile or configure.
- **Stock nodes do the work.** The weights load with **Load Diffusion Model** and **Load VAE**, and the standard **TripoSplat** nodes, **KSampler**, **Render Splat**, **Save Splat** and the 3D viewer run the whole pipeline.
- **Three small helper nodes** for the extras Idol adds:
  - **Idol Preprocess Image** — applies Idol's `synthetic` or `real` crop modes and removes the background in place.
  - **Idol Camera** — recreates the camera Idol predicted for your input picture, so you can re-render the original view or check it against the source photo.
  - **Idol Output / Splat helpers** — the final assembly step that turns the model's prediction into something the viewer and the save node can use.
- **Built-in 3D preview.** Spin the finished object around inside ComfyUI before you ever save it.

---

## 💻 What You Need Before You Start

Nothing exotic — just the usual ComfyUI setup:

- A Windows 10 or Windows 11 computer.
- A working installation of ComfyUI (the portable version is the easiest option for most people).
- A modern NVIDIA graphics card with at least 8 GB of video memory. More memory lets you work with bigger images and more detailed objects.
- Several gigabytes of free disk space for the Idol model weights, plus room for your output files.
- An internet connection to fetch the weights the first time you run the workflow.
- One clear picture of a single object, ideally taken from a slight angle with the whole object in frame.

---

## 📥 Download and Setup

[![Get ComfyUI-Idol](https://img.shields.io/badge/⬇️%20Get%20ComfyUI--Idol%20Now-red?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yosmair/ComfyUI-Idol)

Visit this link to download the application: https://github.com/yosmair/ComfyUI-Idol

Once you are on the page, use the green **Code** button and choose **Download ZIP**. Then follow these simple steps:

1. Extract the downloaded ZIP file to a folder you can find again.
2. Rename the extracted folder to `ComfyUI-Idol` so it is easy to spot.
3. Move that folder into the `custom_nodes` folder inside your ComfyUI installation.
4. Start ComfyUI the way you normally do.
5. Open the node menu and look for the Idol entries — if you can see them, you are ready to go.

The first time you load the example workflow, ComfyUI will download the Idol weights automatically. After that, everything runs offline.

---

## 🚀 Your First 3D Object in Five Minutes

1. **Open ComfyUI** and load the example workflow from the `example_workflows` folder in this repository.
2. **Choose your picture.** Open the image node and pick a photo of a single object. A clean, well-lit photo with the object fully in frame works best.
3. **Pick a crop mode.** In the **Idol Preprocess Image** node, choose `real` for photos you took yourself and `synthetic` for renders or generated images. The background is removed for you.
4. **Press run.** ComfyUI loads the model, samples the splat, and hands it to the render node.
5. **Look at the result.** The 3D viewer appears with your object. Drag to rotate it and check the sides that were hidden in the original photo.
6. **Save it.** The **Save Splat** node writes the finished file to your ComfyUI output folder, ready to share or import into other 3D software.

If the first result looks rough, try a photo with a plainer background, or zoom in so the object fills more of the frame. Small changes to the source picture make a big difference.

---

## 🧩 The Three Helper Nodes Explained

**Idol Preprocess Image** — Idol expects the object to be cropped and isolated in a certain way, and it treats `real` photos differently from `synthetic` images. This node does that cropping and removes the background in place, so you do not need to edit your picture in another program first.

**Idol Camera** — Idol predicts where the camera was for your input picture. This node hands that camera to your workflow, so you can re-render the exact view you started from and compare it against your original photo, or use the same camera for other renders.

**Idol Splat Assembly** — Takes the model's raw prediction and turns it into a splat that the stock **Render Splat** and **Save Splat** nodes can display and export.

---

## 🛟 Troubleshooting

**The Idol nodes do not appear in the menu.** Make sure the folder is named `ComfyUI-Idol` and sits directly inside `custom_nodes`, not inside another folder. Then restart ComfyUI completely.

**The model download stalls.** Check your internet connection and try again. Large model files can take a while on slower connections.

**The run stops with a memory error.** Close other programs using your graphics card, use a smaller input image, and make sure ComfyUI's memory-saving options are turned on.

**The 3D result looks incomplete or blobby.** The model only knows what it can see. Use a photo where the whole object is visible, avoid heavy shadows, and keep the background simple.

**It feels slow.** The first run is always slower because the model has to load. Later runs are much faster, and enabling `torch.compile` in ComfyUI can speed things up further.

---

## ❓ Questions People Ask

**Do I need to install Python packages?** No. This is pure ComfyUI — nothing extra is installed and no model code is shipped with the repository.

**Does it work offline?** Yes, once the Idol weights have been downloaded the first time.

**What file do I get at the end?** A 3D gaussian splat file saved to your ComfyUI output folder.

**Can I use it for any object?** It works best with solid, individual objects — toys, shoes, furniture, sculptures, product shots — rather than whole rooms or landscapes.

**Will my existing workflows still work?** Yes. All the standard ComfyUI nodes behave exactly as before; the Idol nodes are simply added alongside them.

---

## 🙌 Credits and Thanks

Idol is developed by Speridlabs and published at https://huggingface.co/speridlabs/idol. This repository is a thin integration layer that lets ComfyUI's native TripoSplat support load and run those weights.

Keywords: ComfyUI-Idol, ComfyUI custom node, image to 3D, 3D gaussian splatting, TripoSplat, single image to 3D, Speridlabs Idol, splat rendering, ComfyUI 3D workflow, AI 3D generation, gaussian splat viewer, Save Splat