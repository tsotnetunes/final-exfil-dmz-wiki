---
type: mechanic
title: "Server and performance problems"
description: "DMZ's launch week brought server crashes and disconnects that cost players their gear; fixes landed from 20 to 30 Oct 2026. Rejoining, what you lose, open issues and console and PC settings."
status: stable
brain_status: published
sensitivity: public
sources: [clm_fd065cd2a969, clm_ca6990fa1a25, clm_6458fc835c19, clm_3cb352a2f22e, clm_1d86cd054a17, src-codupdates-x-loadout-loss-2026-11-15, src-gfinity-dmz-tech-issues-2026-10-22, src-mw4-launch-patch-notes-2026-10-29, src-westie-dmz-ama-recap-2026-10-11, src-gamerfuzion-dmz-60-players-2026-10-12, src-activision-pc-specs-2026-09-29, src-activision-known-issues-2026-11-30, src-neuralboost-mw4-known-issues-2026-11-19]
aliases: ["server crash", "server crashes", "crash", "crashes", "disconnect", "disconnects", "disconnected", "lost loot", "loot loss", "lost gear after crash", "rejoin", "reconnect", "lag", "performance", "120 FPS", "VRR", "Performance Mode", "network error", "Visibility and Graphics", "graphics", "Server and performance problems", "Security System Exit Glitch", "stuck in security cameras", "stuck holding X camera"]
---
<!-- generated:start -->
Server and performance problems in Modern Warfare 4 DMZ can disrupt matches and cause the loss of operators, gear, and stored equipment. Players must contend with technical faults that wipe their inventory during active gameplay and extraction.

## What happens when crashes or lag occur in a match?

* Players report that system lag can cause a player to be kicked from a DMZ match, resulting in the loss of their operator.
* Players report that playing Modern Warfare 4 DMZ on Xbox can lead to game crashes that result in the loss of gear.
* Players report that when Modern Warfare 4 DMZ crashes during extraction and a player rejoins, the operator is dead.

## Can inventory items disappear outside of matches?

* Players report that the legendary gas mask and radiation suit disappeared after moving them from a backpack to the stash.

_Generated from 0 confirmed and 4 reported claims across 4 posts and 0 patch notes; last rendered 2026-11-04._
<!-- generated:end -->

<!-- human:start -->
DMZ's first week was hit by server crashes and disconnects, and players who dropped out of a match often lost the loadout and gear they had with them [[src-gfinity-dmz-tech-issues-2026-10-22]] [clm_004ae083916b] [clm_9863414622be]. Infinity Ward released server-side changes against the disconnects on 21 Oct 2026, and almost every patch-note update since has listed more stability and crash fixes [clm_2e81dbaa4c19] [[src-mw4-launch-patch-notes-2026-10-29]]. A separate problem, custom Loadouts sometimes vanishing at the end of a match or on getting a Wager Match ticket, has been under investigation since 15 Nov 2026 ([[dmz-loadouts-getting-erased]]) [[src-codupdates-x-loadout-loss-2026-11-15]].

## What happens to your gear if you crash?

If you crash or lose connection, the developers said you should be able to rejoin while that match is still running [[src-westie-dmz-ama-recap-2026-10-11]] [[src-gamerfuzion-dmz-60-players-2026-10-12]]. If you cannot get back in, players report losing the run's loot, as in any failed exfil [clm_004ae083916b] [[src-gfinity-dmz-tech-issues-2026-10-22]]; what a failed run costs is on [[death-and-loss]]. We have found no announcement of compensation or restored items for gear lost to crashes (1 Nov 2026). Newer single reports: a crash during extraction left the Operator dead on rejoining [clm_ca6990fa1a25], and lag got one player kicked with the Operator lost [clm_fd065cd2a969].

## What has been fixed?

| Date | Fix |
| --- | --- |
| 20 and 21 Oct 2026 | Crashes and instability, among them a crash at the door breach in the Breaking New Ground mission; finished matches not being logged; slowdowns on PC while you held a Heartbeat Sensor and a weapon together |
| 21 Oct 2026 | Server-side changes for DMZ server disconnects [clm_2e81dbaa4c19] |
| 23 Oct 2026 | DMZ stability problems including disconnects; crash fixes across all modes; a small PC update [clm_521fb47cb48b] |
| 24 Oct 2026 | A Party Leader could take squadmates out of DMZ against their will, and their Operators were then marked MIA; more PC stability fixes; the lobby map animation was switched off while a fix for hitching was tested |
| 29 Oct 2026 | More stability and crash fixes across modes |
| 30 Oct 2026 | Problems that could crash servers during play; a FOB crash caused by spamming knife attacks |

Unless marked, from the launch patch notes [[src-mw4-launch-patch-notes-2026-10-29]].

## What is still open?

- Dev Error 0x26FEC466 keeps some players, mostly on PC, out of DMZ or stops inventory and loadout actions; reported since 3 Nov 2026 [clm_fe0323f5da42], listed by Activision as under investigation since 25 Nov 2026, with no fix as of 30 Nov 2026 [[src-activision-known-issues-2026-11-30]]. Triggers and steps to try: [[dev-error-0x26fec466]].
- On PC, some players hit a network error as they extracted carrying a Dog Tag they had looted: a known issue in the 24 Oct notes [[src-mw4-launch-patch-notes-2026-10-29]], acknowledged by the developers on 27 Oct [clm_6155f83bd127].
- Final Exfil's known-issues tracker on 1 Nov 2026: general instability in DMZ acknowledged by the developers on 30 Oct; server crashes with loot loss and unstable connections confirmed by several players since 21 Oct; single reports of crashes at exfil, during Story Missions and while loading in, some with lost gear (reported, unverified).
- Items and weapons going missing, single reports on 1 Nov 2026: weapons gone after deploying [clm_f7793beb198d]; a Legendary gas mask and radiation suit gone after a move from backpack to Stash [clm_6458fc835c19].
- Holding the exit button can leave you stuck in a security camera view [clm_a74cf8c0bd17], and one player says this cost a 10-Trait Operator [clm_0ae88ae7a759]. Until it is fixed, use the cameras only when no one is near.

## Which settings affect performance?

- PS5 and Xbox Series X|S: DMZ's Performance Mode needs a display with Variable Refresh Rate [clm_bf0928b1d51a], and players add that 120 FPS also needs a 120 Hz display (reported) [clm_31dd8c9184fe].
- PC: DMZ supports ray tracing and the DLSS 4.5, FSR Redstone and XeSS 3 upscalers [[src-activision-pc-specs-2026-09-29]], but turning ray tracing on greys out DLSS and XeSS until a promised fix lands (reported) [[src-neuralboost-mw4-known-issues-2026-11-19]]; see [[does-dlss-work-with-ray-tracing-in-dmz]]. Requirements and security settings: [[modern-warfare-4]] and [[ricochet-anti-cheat]].
<!-- human:end -->
