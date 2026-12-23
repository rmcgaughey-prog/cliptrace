# ClipTrace for LUNA

LUNA’s OL light on? See where clipping happened, jump to the spot, and loop it while you fix the mix.

ClipTrace logs overloads as your mix plays and can scan timeline audio and mixer signal points with playback stopped. Click a finding to see where to check gain and audition the problem in context.

By **R-McG**. Requires Universal Audio LUNA 3.1.1 or later.

## Install and open

1. Open the ClipTrace `.lunaaddon` installer and follow LUNA’s install prompt.
2. With a session open, choose **ClipTrace** from the **Add Ons** menu or find it among the window add-ons in the **Add Ons Browser**.
3. Play through a mix you’re checking. Click an overload in the list, then choose **Loop** to hear the problem while you make an adjustment.

## Monitor playback

Playback monitoring starts when ClipTrace opens. It continues while LUNA keeps the window loaded in the background. Open ClipTrace once after starting LUNA to activate monitoring. Use **Pause monitoring** to suspend it.

**For the most complete check, run the audio and mixer offline scans and play the session from start to finish with ClipTrace monitoring on.** Clear any held **OL** lights in LUNA before starting playback so ClipTrace can log new trips. Playback checks track, bus, send, cue, output, and compatible plug-in meters that LUNA exposes. Some overloads may still appear only on LUNA’s global **OL** light.

ClipTrace saves the log, including ignored findings, with its LUNA session. It saves the audition settings in LUNA’s preferences on this computer. Repeat trips near the same time on the same meter and channel update the existing finding. Select a finding to jump to its time and track or bus, see which meter tripped, and get a note about where to check gain.

### Keep findings from v0.1.7 and earlier

Older versions keep their data in the installed Add On’s web storage. To migrate it, update the contents of the existing ClipTrace folder in place while LUNA is closed, preserving the folder itself. Open ClipTrace and each session whose old findings you want to carry over. Use the installer for a fresh install. Replacing the installed folder with the installer can clear the old web storage before ClipTrace has a chance to copy it.

Use the magnifying glass field to filter by source, signal point, plug-in name, clip name, channel, or time. In the list, use the arrow keys to move focus and Enter to jump to a finding. Drag the divider at the left edge of the **Time** or **Signal point** header, or focus the divider and use the left and right arrows, to resize its column.

A finding labeled **Monitor output · Output 1–2** means the meter feeding that monitor pair flagged an overload. Check the **Main** track meter, its final insert, and the output routing in **LUNA Audio Settings**. An output meter shows where the overload was measured. Use upstream meters to trace the source. LUNA calls its audio-device layer SuperCore internally. ClipTrace uses the signal point and output name from LUNA’s routing settings.

ClipTrace checks published meters on hidden tracks as well as visible tracks. For a track, bus, send or cue output finding, **Routes to** shows the destinations LUNA reported when the finding was recorded. Follow those destinations downstream and compare the readings at each available insert, bus and output. A plug-in or routing stage with no published clip meter remains an unmeasured part of the signal path.

Times marked with `~` are estimates.

## Scan the timeline offline

Choose **Scan session audio** to scan the accessible WAVs used by the active timeline with playback stopped. ClipTrace checks for samples above full scale at the current clip gain, before fades and mixer processing. It also flags repeated full-scale samples that suggest clipping printed into a source or clip render. Nearby peaks group into one finding. Use Scan mixer to check rendered mixer signal points, and playback monitoring to catch additional overloads.

After you adjust a clip’s gain, mute it, trim it, or replace its audio, run **Scan session audio** again. The scan adds new findings, keeps current findings, and automatically clears old audio findings it could verify as fixed. A skipped file, interrupted scan, or edit during scanning can leave old findings open. The results report how many findings were cleared and which checks were incomplete. The per-file scan limit is 192 MiB.

Lowering clip gain can clear an over at that stage. For clipping printed into the file, audition a clean take or use a de-clipping tool and rescan. Use Scan mixer to check mixer signal points and playback to verify live meter findings.

## Scan tracks and buses offline

1. Stop playback and exit Record mode. Choose **Focused track or bus** to scan the channel in LUNA’s Focus strip, or **All tracks and buses** to include hidden tracks, aux buses and Main Output.
2. Choose **Whole timeline** to scan from the session start through the last active timeline clip plus five seconds of tail, or select a time span in LUNA and choose **Selected time range**.
3. Click **Scan mixer**. ClipTrace renders each channel in floating-point audio at three points: before inserts, after inserts and at the channel output. A finding identifies the point, channel, time and audio stream.
4. Make changes and repeat the same scan. Findings verified clean at the same signal point and range are removed automatically. Ignored findings remain ignored. Live-meter findings still require monitored playback to verify.

Each render is temporary and is removed using LUNA’s file API, including on cancellation. ClipTrace keeps a cleanup record for interrupted renders and retries when you reopen the session. No audio sources or clips are added. The per-render read limit is 192 MiB. For very long sessions or high sample rates, select shorter ranges. Offline results reflect the rendered mix at those three points. Individual insert internals, hardware and certain live signal paths may only be observable during playback; play the entire session with monitoring enabled for the most complete check.

## Audition and verify a fix

1. Select the finding. **Pre-roll** and **Post-roll** default to five seconds each.
2. Use **Play once** to hear the section through its post-roll, or **Loop** to repeat the section while adjusting levels. **Stop** ends the audition and restores the previous loop settings.
3. ClipTrace clears held overload flags on the selected LUNA channel when auditioning a playback finding. For device findings, clear the **OL** light in LUNA if it is held.
4. After a clean monitored pass through the event, ClipTrace removes the finding and ends its audition loop. When the meter cannot provide a clean reading, the finding stays open for another check.

Use **Ignore** to keep an intentional overload out of the open list. It stays in **Ignored** until you select it there and choose **Stop ignoring**. Exit LUNA’s Record mode before navigating or auditioning.
