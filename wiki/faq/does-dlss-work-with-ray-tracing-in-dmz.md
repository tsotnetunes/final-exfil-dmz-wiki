---
type: faq
title: "Does DLSS work with ray tracing in DMZ?"
description: "Not yet: ray tracing in MW4 greys out DLSS and XeSS for Filmic SMAA T2X. Infinity Ward says it is working with NVIDIA on a fix for an upcoming patch; no patch note has it by 2 Dec 2026."
status: stable
brain_status: published
sensitivity: public
sources: [src-neuralboost-mw4-known-issues-2026-11-19, src-insider-gaming-mw4-known-issues-2026-10-22, src-gamegpu-mw4-ray-tracing-blocks-upscalers-2026-10-17, src-raytracedb-mw4-ray-tracing-tested-2026-10-23, src-mw4-season-1-patch-notes-2026-11-05, src-activision-known-issues-2026-11-30, src-activision-pc-specs-2026-09-29]
aliases: ["DLSS ray tracing", "DLSS greyed out", "DLSS not working with ray tracing", "ray tracing DLSS MW4", "VRRT Denoiser", "Resolution Scaling Technique greyed out", "upscaling with ray tracing", "DLSS ray tracing fix"]
stale_after: 2026-12-16
---
<!-- generated:start -->
_No generated text yet. The Brain fills this zone from confirmed claims; nobody edits it by hand._
<!-- generated:end -->

<!-- human:start -->
Not yet. Since early access, turning ray tracing on in Modern Warfare 4 makes the Resolution Scaling Technique setting unavailable, so DLSS and XeSS are greyed out and the game uses its own Filmic SMAA T2X instead; DMZ is no exception [[src-gamegpu-mw4-ray-tracing-blocks-upscalers-2026-10-17]] [[src-raytracedb-mw4-ray-tracing-tested-2026-10-23]]. Before launch, Activision's PC post had listed DLSS 4.5, FSR Redstone and XeSS 3 alongside ray tracing [[src-activision-pc-specs-2026-09-29]].

## Why is DLSS off with ray tracing?
The game's ray tracing runs through its own denoiser, the VRRT Denoiser. The developer's known-issues list says resolution scaling (DLSS) is unavailable while that denoiser is on because of known visual artifacts [[src-insider-gaming-mw4-known-issues-2026-10-22]] [[src-neuralboost-mw4-known-issues-2026-11-19]]. DLSS Ray Reconstruction, which was in the PC beta, was dropped over artifacts too, per PC Games Hardware (reported) [[src-raytracedb-mw4-ray-tracing-tested-2026-10-23]].

## Is a fix coming?
Infinity Ward's Trello card says it is working with NVIDIA to bring DLSS back alongside the denoiser in an upcoming patch, with no date; the card was last changed on 19 Oct 2026 (reported) [[src-neuralboost-mw4-known-issues-2026-11-19]]. No fix appears in the Season 1 patch notes, updated to 23 Nov 2026 [[src-mw4-season-1-patch-notes-2026-11-05]], and Activision's own known-issues page of 25 Nov 2026 does not mention the problem [[src-activision-known-issues-2026-11-30]]. Whether Season 1 Reloaded, out on 2 Dec 2026, fixes it is not known yet. After an update, turn ray tracing on and see whether Resolution Scaling Technique can still be chosen.

## What about AMD and Intel cards?
XeSS is blocked the same way [[src-raytracedb-mw4-ray-tracing-tested-2026-10-23]]. PC Games Hardware found that Radeon RX 6000, 7000 and 9000 cards can still use FSR 4.1 with ray tracing (reported) [[src-raytracedb-mw4-ray-tracing-tested-2026-10-23]], although an early-access test saw FSR blocked too [[src-gamegpu-mw4-ray-tracing-blocks-upscalers-2026-10-17]].

## Which should you use in DMZ?
Ray tracing costs a lot of performance [[src-raytracedb-mw4-ray-tracing-tested-2026-10-23]]: its Low preset adds ray-traced reflections and High adds ray-traced global illumination, rendered at native resolution [[src-gamegpu-mw4-ray-tracing-blocks-upscalers-2026-10-17]]. While DLSS is unavailable with it, ray tracing off and DLSS on is the faster choice. Other PC problems: [[server-and-performance-issues]]; requirements: [[does-dmz-need-tpm-2-0-and-secure-boot]].
<!-- human:end -->
