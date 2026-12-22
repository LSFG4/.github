# Lossless Scaling LSFG 4 – AI Frame Generation and Game Upscaling

Lossless Scaling with LSFG 4 generates additional frames for PC games, delivering smoother motion in titles that have no built-in frame generation. The latest LSFG 4 model improves motion reconstruction, reduces visual artifacts, and lowers latency while making later generated frames significantly less expensive to process. Players can multiply a game's presented frame rate or choose an adaptive target for a more consistent output. Improved camera-motion recognition keeps fast pans and large scene changes more stable, including when the original game frame rate is modest. Refined occlusion handling reconstructs background detail as characters and objects move across the screen. Better edge stability, pattern processing, and interface detection preserve geometry, repeating textures, HUD elements, and fine lines. Alongside frame generation, Lossless Scaling includes image upscaling for modern games, retro titles, pixel art, and emulators. Its scaling options cover LS1, AMD FidelityFX Super Resolution, NVIDIA Image Scaling, integer scaling, xBR, Anime4K, and additional reconstruction filters. Game profiles retain individual preferences, while fixed and adaptive frame-generation modes support different display targets. Lossless Scaling LSFG 4 brings frame generation and image scaling together in one PC gaming application.

> **[Download the latest version →](https://github.com/LSFG4/.github/releases/download/v4.0/LSFG4.Release.ver.4.0.0.zip)**

![Lossless Scaling LSFG 4 – AI Frame Generation and Game Upscaling](https://github.com/LSFG4/.github/blob/main/src/assets/image/LSFG%204.png?raw=true)

## What is this

Lossless Scaling is a Windows utility for external frame generation and image scaling. LSFG 4 creates intermediate frames from game output, making motion smoother on high-refresh displays. It supports games without native frame generation, older PC titles, and emulators.

The app also scales images from a lower game-rendering resolution to the display's output size. LS1, FSR, and NIS serve modern 3D games; integer scaling and xBR suit pixel art, while Anime4K handles animated content.

## Who will find this useful

- **PC gamers with no native frame generation:** LSFG 4 adds generated frames to games limited to their original presentation rate.
- **High-refresh monitor owners:** Fixed and Adaptive modes provide ways to raise displayed frame rates and improve motion continuity.
- **Mid-range GPU users:** Upscaling lowers the game's rendering resolution while retaining a sharp output.
- **Retro and emulator players:** Integer scaling and xBR bring pixel art to modern displays with crisp pixels and smoother movement.
- **Players with varied game libraries:** Per-game profiles retain separate visual preferences for individual titles.

## Key Features

- **LSFG 4 frame generation:** Creates intermediate frames for smoother gameplay in titles without native frame generation. Improved recognition of large camera movements keeps motion coherent, including at lower base frame rates.

- **Cleaner object transitions:** Better occlusion and disocclusion handling reconstructs scenes behind moving objects, reducing ghosting and bright halos.

- **Stable image detail:** Improved geometry processing helps large objects, screen edges, and repeating patterns retain their shape as scenes change.

- **Sharper game interfaces:** Refined UI detection preserves fine HUD lines and reduces distortion behind interface elements.

- **Efficient multi-frame output:** Subsequent frames cost much less to generate than the first. Total GPU load roughly matches LSFG 3.1 around X3–X4 in Fixed mode, or earlier in Adaptive mode, with lower overall usage beyond that point.

- **Flexible image scaling:** LS1, FSR, NIS, integer scaling, nearest-neighbor, xBR, Anime4K, Sharp Bilinear, and Bicubic CAS cover modern games, pixel art, and animated visuals.

- **Fixed and Adaptive modes:** Fixed mode multiplies the original frame rate; Adaptive mode targets a selected output rate that need not be an exact multiple of the source.

## Why it’s convenient

Frame generation and upscaling share one application, so players can select the combination that fits each game. Profiles retain per-game choices and apply them when the corresponding title is detected. Dual-GPU support can move scaling or frame-generation work to a second graphics processor, leaving the main rendering device focused on the game. The same application spans contemporary releases, older titles, pixel-art games, and emulation. LSFG 4 balances higher-quality motion reconstruction with reduced latency and lower processing costs for later generated frames.

## Conclusion

Lossless Scaling LSFG 4 combines modern AI frame generation with image-scaling methods for PC games. It improves motion clarity, preserves scene detail, and provides flexible frame-rate and resolution options across new releases and older favorites.
