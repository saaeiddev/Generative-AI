# GENERATIVE AI — The Creative Playground

An interactive, comic-inspired learning experience that introduces generative AI through playful visuals, 3D motion and hands-on explanations.

## Explore

- **Interactive 3D hero scene** built with Three.js: rotate the creative core with pointer or touch movement.
- **Six generative AI modalities:** language, images, audio, video, 3D and code.
- **Four model walkthroughs:** diffusion, autoregressive language models, GANs and VAEs.
- **Prompt Lab:** assemble and copy a structured creative prompt.
- **Knowledge check:** a short, replayable three-question quiz.
- Responsive layout, keyboard focus states and reduced-motion support.

## Run locally

This is a static website; there is no build step or package installation.

Because the 3D scene uses an ES module, serve the folder over HTTP instead of opening `index.html` directly:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

The Three.js module and Google Fonts are loaded from their public CDNs, so an internet connection is needed for those enhancements. The rest of the page remains readable without the 3D module.

## Publish with GitHub Pages

In the repository, open **Settings → Pages** and select **Deploy from a branch**, choose **main** and the **/(root)** folder, then save.

Once GitHub Pages finishes publishing, the site is available at:

<https://saaeiddev.github.io/Generative-AI/>

## Important note

The Prompt Lab is a local prompt-building demo. It does not call an AI model or generate images. The educational walkthroughs are simplified explanations; real model architectures and generation pipelines can vary.
