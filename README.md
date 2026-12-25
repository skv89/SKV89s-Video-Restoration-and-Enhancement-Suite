# SKV89’s Video Restoration and Enhancement Suite

Restore an old low quality noisy clip, compare two upscalers on the same frame or queue a group of videos for export. The Suite runs on your Windows PC with a compatible NVIDIA GPU. You can start with a single enhancer and add others as you need them.

Note: I built this Suite for my own use and maintain it as a "**hobby**". I’ve tested it only on my Windows PC, which has 96 GB of GPU memory (VRAM) and 96 GB of system RAM. On other systems, you may encounter issues I haven’t seen. Some enhancers may need different settings or more memory than your PC has.

Use Render preview to estimate memory use for your clip and settings. A full export can use more, so leave some headroom. If you run out of memory, try processing fewer frames at a time or enable tiling where available. Hover over individual settings for guidance.

The defaults are a starting point. To find the fastest settings for your hardware, compare export speeds on the same clip in the Benchmarks tab.

![The Enhance tab with a movable divider between the original street scene and the 4K ReCaVSR preview](screenshots/recavsr-preview.png)

*Move the divider in **Enhance** to compare the original (left, 1920×800) with the **ReCaVSR** 4K preview (right, 3840×1600). Both keep the widescreen framing.*

## Start with one clip

1. Extract the complete Windows ZIP to a short, writable folder on a local drive with space for models and output. Keep the executable and its folders together.
2. Open **SKV89's Video Restoration and Enhancement Suite.exe**. In **Setup**, choose an enhancer and select **Install selected**. Review the file list, disk space and applicable terms. Setup needs internet access for these downloads.
3. In **Enhance**, browse to a video. Set the crop first. Pick an enhancer and check **Output scale** against the resolution you want to deliver.
4. Seek to a face or a shot with movement and choose **Render preview**. Middle-click the picture to fit it to the viewer. Use **Compare** to try two settings on the same frame.
5. In **Export**, choose the destination, codec, quality and audio settings. Return to **Enhance**, choose **Add to queue**, then open **Batch queue** and choose **Start queue**.

## Compare two enhancers

In **Compare**, choose **Side by Side** to zoom and pan both previews together. The examples below use frame 44,155 at 30:41.590, just like the split view above. Look at the headband pattern and the outline of the face.

**Example: Kandinsky** (left) doubles the original to 3840×1600. **AdaRefSR** (right) restores a 960×400 input to 1920×800.

![The Compare tab showing the same face in the 4K Kandinsky preview and the 1920 × 800 AdaRefSR preview](screenshots/kandinsky-adarefsr.png)

**Example: FlashVSR+ Turbo** (left) outputs 3840×1600. **SeedVR2 3B** (right) uses a 1440-pixel short edge for 3456×1440.

![The Compare tab with FlashVSR+ Turbo at 3840 × 1600 and SeedVR2 at 3456 × 1440](screenshots/flashvsr-plus-seedvr2.png)

## Batch queue

Review the enhancer, destination, size and format for each video before starting the queue.

![Batch queue with 24 example videos ready to export using different enhancers and formats](screenshots/batch-queue.png)

## Choose a starting point

| Goal | Try first | What to check |
| --- | --- | --- |
| A quick upscale | RTXVideo | Look for halos on lettering and movement around fine edges. |
| Gentle cleanup at the original size | RVRT with DAVIS | Compare grain, skin texture and detail in motion. |
| Restore a lower-resolution source when speed is important | NanoVSR or BasicVSR++ | NanoVSR is most useful at 540p or below. Compare small text before increasing the output size. |
| Restore moving footage with generative diffusion VSR models | ReCaVSR, RelayVSR, SEEDVR2, Kandinsky, FlashVSR+ | Check faces and scene changes. Compare skin, eyes and lettering. Strong restoration can invent detail. |

The **Enhancer guide** explains the other choices. Hover over an option before selecting it to see supported settings and measured examples where available. Some acceleration options depend on the GPU generation, driver, output size and available memory.

<details>
<summary>All 26 enhancers by task</summary>

| Task | Enhancers |
| --- | --- |
| Denoise, deblur or enlarge | BasicVSR++, RVRT |
| Restore black-and-white film | RRTN |
| Clean and enlarge | RealBasicVSR |
| Restore or enlarge with nearby frames | DLoRAL, FastVR, FlashVSR+, InfVSR, JoyAI-Echo-SR, PS-SR, ReCaVSR, SATB-VR, SeedVR2, STCDiT, SwiftVR |
| Enlarge with nearby frames or a reference | AdaRefSR, AVSR-Diff, EvTexture, Kandinsky, NanoVSR, RelayVSR, SparkVSR, UltraFlash, UltraVSR |
| Process each picture independently | RTXVideo, VOSR2 |

Choose an enhancer in **Setup** to see its components. Expand the list to select a single model where available. Some choices have additional terms or hardware requirements.

</details>

## Estimate memory and export speed

Use a full frame and full export context for a closer memory check. Preview shows the render time and sampled **job VRAM** and **job system RAM**. A cached frame can reappear almost instantly. That is separate from its original render time. Leave headroom for longer batches, encoding, other apps and any compilation.

**Restored frame** shows a picture before compression. **Encoded frame** lets you inspect compression. For speed, use **Add test** in **Benchmarks** with your intended crop, settings and codec. Compare **Warmed export FPS** over several complete processing groups. It counts encoded pictures after startup. **Warmed AI FPS** covers the model alone.

When an enhancer needs earlier frames for motion history, a later **Start picture** adds preparation time. Choose picture 1 for the quickest start. Only the selected range goes into your sample.

For repeat comparisons with ReCaVSR, enable **Compile transformer** and **Fixed compiler settings**. This keeps the order of calculations more consistent. Leave **Fixed compiler settings** off for faster exports.

## Storage and recovery

Setup shows download size and peak space for the current selection. **Install all** can require more than 400 GiB. Clear optional groups you do not need. Review the terms for each component before including it.

If an installation is interrupted, return to **Setup**, check the affected enhancer and retry. If an export fails, inspect **Monitoring & logs** and the job in **Batch queue** before retrying. Keep the original video and any partial output until you have checked the finished file.

## Components

The [installation and recovery guide](INSTALL.md) covers first use and how to return to an earlier copy.

The Windows ZIP contains the application, its interface libraries, small inference assets and notices. Setup obtains the large models and additional software separately. Components have their own hardware requirements and licensing conditions. See **Third-party notices.txt** and the **licenses** folder in the package.
