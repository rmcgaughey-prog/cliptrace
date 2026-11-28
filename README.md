# ClipTrace for LUNA

Find where your LUNA mix overloads and jump straight to the problem. Scan playback or session audio, then audition each finding with adjustable pre-roll and looping.

By **R-McG**. Requires Universal Audio LUNA 3.1.1 or later.

## Install and open

1. Open the ClipTrace `.lunaaddon` installer and follow LUNA’s install prompt.
2. With a session open, choose **ClipTrace** from the **Add Ons** menu or find it among the window add-ons in the **Add Ons Browser**.

## Monitor playback

Playback monitoring starts when ClipTrace opens. It continues while LUNA keeps the window loaded in the background. Open ClipTrace once after starting LUNA to activate monitoring. Use **Pause monitoring** to suspend it.

The log is saved on this computer per LUNA session. Repeat trips near the same time on the same meter and channel update the existing finding. Select a finding to jump to its time and track or bus, see which meter tripped, and get a note about where to check gain.

A finding labeled **Monitor output · Output 1–2** means the meter feeding that monitor pair flagged an overload. Check the **Main** track meter, its final insert, and the output routing in **LUNA Audio Settings**. An output meter shows where the overload was measured. Use upstream meters to trace the source. LUNA calls its audio-device layer SuperCore internally. ClipTrace uses the signal point and output name from LUNA’s routing settings.

Times marked with `~` are estimates. Monitoring covers exposed track, bus, send, cue, device, and compatible insert meters. LUNA’s global **OL** light can also reflect a signal point whose meter ClipTrace cannot read.

## Scan the timeline offline

Choose **Scan session audio** to check the accessible WAVs used by the active timeline, including available clip renders. This works with playback stopped. ClipTrace flags repeated full-scale samples as **Possible clipping** and floating-point samples above full scale as **Above full scale**.

This scan checks audio files. Monitor playback to check the signal after mixer gain, routing, summing, and plug-in processing. ClipTrace reports skipped files and clip segments. The per-file scan limit is 192 MiB.

Use lower clip gain to create downstream headroom. For distortion already printed into a take, audition a clean alternative or use a de-clipping tool. Scan session audio again to clear findings from clips that have been repaired or replaced and verified by the new scan.

## Audition and verify a fix

1. Select the finding. **Pre-roll** and **Post-roll** default to five seconds each.
2. Use **Play once** to hear the section through its post-roll, or **Loop** to repeat the section while adjusting levels. **Stop** ends the audition and restores the previous loop settings.
3. ClipTrace clears held overload flags on the selected LUNA channel when auditioning a playback finding. For device findings, clear the **OL** light in LUNA if it is held.
4. After a clean monitored pass through the event, ClipTrace removes the finding and ends its audition loop. When the meter cannot provide a clean reading, the finding stays open for another check.

Use **Ignore** to keep an intentional overload out of the open list. It stays in **Ignored** until you select it there and choose **Stop ignoring**. Exit LUNA’s Record mode before navigating or auditioning.
