# Roadmap review notes

## OS update safety and plugin coverage

- Shorten “legacy VST coverage” to “VST coverage” in the roadmap introduction. Leave VST2 support out of Omarchy Studio’s scope.
- Reconsider the Wine/yabridge architecture. The long-term goal is to attract enough musicians and producers that plugin vendors see a reason to ship and maintain native Linux builds. LV2 is one format to consider, alongside CLAP and native Linux VST3.
- Keep filesystem snapshots and rollback. Studios have historically put off macOS and Windows updates because an update could break software they already paid for. A bootable snapshot gives them a way back to a working setup and makes regular updates easier to adopt.
- Make stable updates the goal and preserve compatibility where practical. For older software, explore ways to carry projects and sounds forward, such as exporting tracks or stems. Where a native replacement can do the job as well or better, give studios a path to adopt it.

## Building a native Linux plugin ecosystem

- Agent-assisted development makes plugins easier to build. Explore partnerships with smaller plugin makers and communities like The Audio Programmer (`@theaudioprogrammer`) to help bring more native Linux plugins to Omarchy Studio and build an audience for them.
- Give musicians a complete setup on day one. Bundle a broad set of free or inexpensive audio software and plugins with Omarchy Studio, ready to use in Ardour, REAPER, and other supported Linux DAWs. Aim for one of the most comprehensive affordable audio suites available out of the box.

## Latency, jitter, and routing

- Establish what stock Omarchy already provides before adding real-time tuning. RTKit lets PipeWire request real-time scheduling for audio threads. Measure what Studio tuning adds against that baseline using physical round-trip latency, timing variation, and audio dropouts.
- REAPER currently asks users to choose among ALSA, JACK, and PulseAudio. That exposes plumbing during basic setup, much like choosing among DirectSound, WASAPI, and ASIO on Windows. Aim for one supported audio setup that works out of the box for nearly everyone, with manual backend and routing controls available when needed.
- Explore a wrapper or DAW-specific defaults that put audio apps on the same PipeWire setup. A musician should be able to select an interface, record and monitor, and route audio between apps without having to choose a backend.
- Beat CoreAudio on the everyday experience. Compare how easily a new user can set up an interface, monitor a recording, and route audio between apps. Verify low latency and reliable playback under matched conditions.

### Omarchy audio controls and interface support

- Build an Omarchy audio control plugin along the lines of the existing PipeWire control. Give it two views. The simpler view (name open) covers common tasks like switching Bluetooth devices and choosing a microphone or speaker. **Studio** exposes interface selection, sample rate, bit depth where the hardware exposes it, buffer size, and routing.
- Let users switch devices and change supported settings live without restarting the system. Show which settings are active and make it clear when a change will briefly interrupt audio or requires a DAW to reconnect.
- Aim for broad compatibility with popular current interfaces sold through retailers like Sweetwater, including models from Focusrite, Universal Audio, and RME. Verify support by model, including basic playback and recording, available rates and channels, and any mixer or loopback controls the device exposes.
- Build in software loopback like Voicemeeter Banana or Loopback for Mac. Let users route audio from one app into another as a selectable input, such as recording browser audio in REAPER while still hearing it on headphones.

### CLAP development and moving to Omarchy

- Measure CLAP adoption before choosing a preferred format. Check which major DAWs support it, which vendors ship it, how many of those plugins have native Linux builds, and what evidence exists of musicians using it in real sessions. Bitwig and u-he are potential partners if the evidence supports investing in CLAP.
- Treat native Linux VST3 as part of the migration path because VST3 is widely used. Where vendors ship Linux builds, verify whether existing projects recall the plugin and its saved settings. Help users identify what will transfer and carry over the sound of plugins they still need through printed tracks or stems.
- Reconsider Windows VST3 over Wine as a supported architecture. A Wine bridge addresses only the Windows side, and the roadmap review has yet to identify a corresponding path for Mac-only plugins. Build the migration experience around native Linux builds, tested project transfer, and practical replacements.

## Agentic studio and its audience

- Ship ready-to-use MCP servers for the major audio applications so agents can work with the tools musicians already use. Define coverage around what users can actually do in each application.
- Give musicians and sound designers a guided way to turn a prompt into a plugin they can audition and revise. Bundle skills that guide the agent through building and testing. Explore a sandbox for building and running generated code before it reaches a live session, with automated checks for crashes, excessive output levels, and audio dropouts.
- Make the studio a place to produce music, do audio work, and build original audio software. The audience is people who want to make creative decisions and shape the result, including those who want agents to help them make tools of their own.
- Suno-style services serve people who want to prompt music to listen to or publish, including people who do not make music themselves. Those are valid uses. This studio is for creators who want direct control over their work and may choose to bring agents into the process.
- Keep “Omarchy Studio” as a working name. Revisit it once the audience and product promise are clearer.

## DAW strategy and vendor support

- **Pro Tools** remains an important reference for film and TV workflows. It has a long reputation as the industry standard and for moving slowly. Check what recent releases have improved before judging where Omarchy Studio could offer a better workflow.
- **REAPER** is the first DAW to support well and the initial benchmark for anything Omarchy Studio aims to improve. Its low cost, flexible workflows, and evaluation that keeps running helped it win over a generation of users. It was created by Justin Frankel, who also created Winamp. REAPER already runs on Omarchy. Start with the user's friction around floating windows in Hyprland, then explore closer support from Cockos.
- **Ableton Live and FL Studio** cover a different set of workflows, especially for electronic music. Ableton Live is also widely used in sound design. Some producers use Live alongside REAPER or Pro Tools, so good REAPER support alone leaves part of their workflow uncovered. Evaluate Ableton Live next and explore whether Ableton would help support Omarchy users.
- For each major workflow, aim to support the leading tool or offer a demonstrably better way to do the work. Judge coverage by the tasks people rely on and how easily they can bring their projects and habits over.

### Film and TV audio handoffs

- Support AAF and OMF interchange that works with Pro Tools, or prove a substantially better handoff with real film and TV projects. Verify that timelines, edits, and media arrive in the right places and that picture changes can be handed off without unnecessary rework.
- Explore a video editor that could beat Premiere Pro and Final Cut Pro for professional editing and make audio handoffs to REAPER and Pro Tools easier. Test the complete workflow from a picture edit through the audio handoff and final mix delivery.

### Plugin installation, updates, and licensing

- Many major plugin vendors require a dedicated desktop app, often built with Electron, to install and update plugins and activate licenses. A studio can end up managing several vendor apps just to keep its plugins working.
- Work with plugin makers toward a simpler way to install, update, and license their software on Omarchy. If vendor cooperation falls short, build or partner on native plugins that can compete on quality and offer a consumer-friendly licensing model. Explore straightforward activation, offline use, and easy license recovery when moving to a new machine.
