# Shiki Soku Ze Ku

English | [日本語](README_JP.md)

![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Python](https://img.shields.io/badge/Python-3.10+-green)
![ComfyUI](https://img.shields.io/badge/Backend-ComfyUI-orange)
![License](https://img.shields.io/badge/License-Free-lightgrey)

A unified multimedia generation frontend for ComfyUI.

Generate images, videos, voices and music from a single interface.

<img width="1482" height="931" alt="2026-11-25 205331" src="https://github.com/user-attachments/assets/6af4511b-a1bc-48d5-8b73-0aaa2d058d96" />

Please note that this app is primarily in Japanese.
If you wish to use it in another language, please enable your browser's built-in translation feature.

Community localizations: the [English](LOCALISATION_EN.md) and [French](LOCALISATION_FR.md) editions were kindly provided by a fan. They are based on an older version and do not include later updates.

### Download (zip) → https://github.com/livryl/ShikiSokuZeKu/releases/tag/v1.0.8B

Please use the zip file listed under **Assets** on the release page (not "Source code").

## Features

### Image Generation
- Text to Image (T2I)
- Image to Image (I2I)
- PNG Info import
- Model browser with thumbnails
- LoRA management
- Prompt autocomplete (Danbooru tags, data not included - see Notes)
- Optional prompt expansion / translation (Japanese to English)

### Video Generation
- MiniMax H3 (GGUF) support
- Reference image and audio guidance
- Multi-scene generation
- Automatic scene stitching
- Long-form video workflow
- Seed finder

### Voice Generation
- Irodori-TTS v5 integration (v4 support ended in v1.0.8)
- Voice cloning
- Voice Design support
- Emoji-based emotion control

### Music Generation
- Stable Audio 3 / Acestep 1.5 / ACE Music Flash integration
- Music and sound effect generation
- Optional prompt enhancement

## Requirements

- Windows
- ComfyUI
- Python 3.10+

Additional requirements (models and custom nodes) depend on which features you want to use.

## Installation

1. Start ComfyUI
2. Download the zip from the [Releases page](https://github.com/livryl/ShikiSokuZeKu/releases/tag/v1.0.8B) and extract it
3. Run `start.bat`
4. Open the interface in your browser

Detailed setup instructions (in Japanese) are available in:

- [README_JP.md](README_JP.md)
- `README_setup.txt` (included in the zip)

## Setup tab

With ComfyUI running, the Setup tab can check for missing models and custom nodes and help install the supported ones, so you do not have to find every file and place it in the right folder yourself.

- **Models**: missing files can be downloaded directly from their distributors into the correct ComfyUI folders, with resume, cancellation, free-space checks, and no overwriting of existing files.
  - Examples: Qwen3.5 2B, Anima VAE/text encoder, MiniMax H3, Stable Audio 3, ACE-Step 1.5, and ACE Music Flash.
  - Still manual: the Anima model itself, the MiniMax H3 Turbo LoRA, and Irodori-TTS v5 models.
- **Custom nodes**: installation help is available for `comfy_IrodoriTTS_v5`, `comfy_ShikiSoku_H3Cache`, ComfyUI-KJNodes, ComfyUI-GGUF, and ComfyUI-MiniMaxH3-Accelerator. Existing folders are not overwritten, and ComfyUI must be restarted after installation.
- The ComfyUI location is detected automatically and can be overridden in the settings.

Some downloads are large. Please check your free disk space and each distributor's license and terms before downloading.

## Supported Generators

| Type | Backend |
|--------|--------|
| Images | ComfyUI |
| Video | MiniMax H3 |
| Voice | Irodori-TTS v5 |
| Music | Stable Audio 3 / ACE-Step 1.5 / ACE Music Flash |

## Notes

- This project acts as a frontend for ComfyUI.
- Models are not included.
- Some workflows may require additional custom nodes.
- Tested mainly with RTX 3060 12GB.
- Image generation is mainly tested with Anima. Other model types (SDXL, Krea2, Flux2 Klein, Z-Image) are experimental.
- If ACE Music Flash produces near-silence or noise, check whether ComfyUI was started with `--use-sage-attention`. Restarting ComfyUI with `--use-pytorch-cross-attention` fixed this in the author's environment.
- Tag autocomplete data is not included, because it is distributed externally.
  Download it from [here](https://civitai.com/models/2018479/danbooru-tag-complete-csv-tagcompleteand), then place `danbooru.csv` (required) and `danbooru-jp.csv` (Japanese translations, optional) in the `Data` folder.
  The files in the zip have different names, so they need to be renamed. See [README_JP.md](README_JP.md) for details.
  The app works without it; only the autocomplete will be unavailable.

## License

This project is distributed free of charge.

Please follow the licenses and usage terms of all third-party models, custom nodes, and datasets used with ComfyUI.

## Acknowledgements

Special thanks to the ComfyUI community and the developers of:

- ComfyUI
- MiniMax H3
- Stable Audio 3
- Ace Step 1.5
- Ace Music Flash
- Irodori-TTS
- Various custom node contributors

## Author

2026 ATF (えーてぃーえふ) Livryl
https://x.com/ATFdrei

🌐 Official Website (Japanese text only)
https://sites.google.com/view/ashentownfusion
