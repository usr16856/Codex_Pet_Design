# Vision Toolchain

This file records the local external tools available for precise Codex pet image repair, QA, and packaging support.

Installed on 2026-06-25 under `C:\Users\god94\.codex\tools` so the setup does not require administrator rights.

## Installed Tools

| Tool | Version Verified | Local Path | Primary Use |
| --- | --- | --- | --- |
| ImageMagick | `7.1.2-26 Q16-HDRI x64` | `C:\Users\god94\.codex\tools\imagemagick\magick.exe` | Deterministic crop, resize, montage, alpha inspection, color-space conversion, and quick previews. |
| FFmpeg | `8.1.1 essentials` | `C:\Users\god94\.codex\tools\ffmpeg\bin\ffmpeg.exe` | GIF/video preview rendering, frame extraction, and animation diagnostics. |
| Python vision venv | `Python 3.10.11` | `C:\Users\god94\.codex\tools\vision-py310\Scripts\python.exe` | OpenCV, scikit-image, rembg, SAM 2, and measurable QA scripts. |

The user PATH includes the ImageMagick and FFmpeg directories. Use the explicit Python venv path for vision scripts instead of the system `python`, because the system Python is `3.8` and is not suitable for SAM 2.

## Python Packages

Verified imports in `vision-py310`:

| Package | Version | Use |
| --- | --- | --- |
| `opencv-python` / `cv2` | `4.13.0.92` | Contours, masks, local transforms, morphology, edge and component analysis. |
| `scikit-image` | `0.25.2` | SSIM, labeling, segmentation utilities, measurable image comparison. |
| `rembg` | `2.0.69` | Background removal and alpha-mask proposals. |
| `onnxruntime` | `1.23.2` | CPU inference backend for rembg and ONNX tools. |
| `torch` | `2.12.1+cpu` | CPU PyTorch backend for SAM 2. |
| `torchvision` | `0.27.1+cpu` | SAM 2 dependency and tensor image utilities. |
| `SAM-2` / `sam2` | `1.0` | Promptable segmentation and mask proposals. Installed from the official Meta repo with `SAM2_BUILD_CUDA=0`. |

## Local Models

| Model | Local Path | Use |
| --- | --- | --- |
| rembg `isnet-anime` | `C:\Users\god94\.u2net\isnet-anime.onnx` | First-pass masks for anime/illustration-style character art. |
| rembg `u2net` | `C:\Users\god94\.u2net\u2net.onnx` | General foreground/background removal. |
| SAM 2.1 Hiera Tiny | `C:\Users\god94\.codex\tools\models\sam2\sam2.1_hiera_tiny.pt` | CPU-friendly promptable segmentation. Use config `configs/sam2.1/sam2.1_hiera_t.yaml`. |

## Usage Policy

Use this toolchain for deterministic or measurable work around image generation, not as a replacement for user approval or visual QA.

- Use ImageMagick for fast reproducible montage, crop, resize, alpha inspection, and contact-sheet assembly.
- Use FFmpeg for GIF/video previews and frame-level motion checks.
- Use OpenCV/scikit-image for connected components, bounding boxes, edge noise, color spill, alpha residue, SSIM, and overlay comparisons.
- Use rembg when a fast foreground/background mask is enough or as a first-pass matte proposal.
- Use SAM 2 when a repair needs a more deliberate mask around hair, headphones, hands, jacket layers, or local silhouette regions.

For Neon Veyra, prefer these tools before asking image generation to redraw a user-accepted layer. They are especially useful for:

- rear hair/head-shape comparisons
- headphone/hair seam masks
- row-level extra-hand or detached-fragment detection
- jacket/body compositing checks
- black-background fringe audits
- frame-to-frame proportion drift checks

## Caveats

- SAM 2 is installed for CPU use on Windows. The official project recommends WSL/Linux for full support, and CUDA post-processing is disabled here.
- rembg `isnet-anime` and `u2net` models are already downloaded locally. Other rembg models may still download on first use.
- Tool output can make better masks and diagnostics, but final acceptance still requires visual review against the character bible and the row QA checklist.

## Verification Commands

Run these from PowerShell when the environment needs to be checked:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','User') + ';' + [Environment]::GetEnvironmentVariable('Path','Machine')
magick -version
ffmpeg -version
& "$env:USERPROFILE\.codex\tools\vision-py310\Scripts\python.exe" -c "import cv2, skimage, rembg, onnxruntime, torch, torchvision, sam2; print('vision toolchain ok')"
```

Smoke test evidence collected on 2026-06-25:

- `magick` created `C:\Users\god94\AppData\Local\Temp\codex-magick-probe.png`.
- `ffmpeg` created `C:\Users\god94\AppData\Local\Temp\codex-ffmpeg-probe.png`.
- Python import test passed for `cv2`, `skimage`, `rembg`, `onnxruntime`, `torch`, `torchvision`, and `sam2`.
- OpenCV/scikit-image component and SSIM test returned `components=1` and `ssim_self=1.000`.
- rembg loaded `isnet-anime` and returned a `64x64` RGBA output.
- SAM 2 loaded `sam2.1_hiera_tiny.pt` on CPU and returned model class `SAM2Base`.

## Sources

- ImageMagick: https://imagemagick.org/
- FFmpeg: https://www.ffmpeg.org/
- OpenCV: https://docs.opencv.org/
- scikit-image: https://scikit-image.org/docs/stable/
- rembg: https://github.com/danielgatis/rembg
- SAM 2: https://github.com/facebookresearch/sam2
