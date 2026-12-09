# Changelog

zoompilot release notes, newest first. The release channel is
`zoompilot/main`.

<!-- The release history lives here; zoompilot.ai shows only the current
     release and links to this page. Add each release at the top. -->

## 2026.12.09-24 (2026-12-09)

Synced with openpilot of 2026-12-04 and sunnypilot of 2026-12-03. Updating installs AGNOS 20.8.

- **openpilot.**
    - Pulls away sooner when the car ahead leaves a stop.
    - Smoother acceleration toward your set speed.
    - Each driving personality has its own acceleration and following distance.
    - Standard accelerates quicker on a clear road, when Set Speed Assist is off.
    - Sleep warning also shows while disengaged; repeated warnings lock openpilot out until the car is restarted.
    - Slows down harder when the driver does not respond.
    - comma 4: speed dial on stock ACC, personality changes show on screen, snappier swipe between home and camera.
- **sunnypilot.**
    - MADS pause on brake: works even if you engage with the brake held.
    - Neural network steering: no more sudden full steering at walking speed.
    - Volkswagen MQB, PQ and MLB: Intelligent Cruise Button Management.
- **zoompilot.**
    - [Lane change](../features/lane-changes.md): own settings menu, with a new option to require a nudge below a speed you choose.
    - [Lane change smoothing](../features/lane-changes.md#lane-change-smoothing): slower levels no longer drift over lane lines.
    - [Speed limit](../features/speed-limit-assist.md) prompt waits until you stop pressing + or -, so a tap can't push the set speed past what you chose.
    - Camera offset applies from the start of a drive.
    - comma 4: rainbow path lines up with the lane again.
    - sunnylink: map downloads and SSH work again; Always Offroad and Alpha Longitudinal can be set remotely.
    - jetlink: less delay from camera to big model; can connect over an iPhone hotspot, set over SSH.
- **Mazda 2022+ steering, rebuilt on the car's decoded EPS firmware.**
    - Stronger steering, and sharp turns under 20 mph reach full steering 3x faster.
    - Steering comes back about a second sooner after a stop.
    - At parking speed the wheel stops on target instead of spinning past, and lets go smoothly when you steer against it.
    - Fewer steering faults when pulling away, and fewer false "Steering Assist Temporarily Unavailable" alerts.
- **Mazda [alpha longitudinal](../features/alpha-longitudinal.md).**
    - Until openpilot takes over gas and brake, the screen and distance button work like stock cruise.
    - Better wording for status when longitudinal enabling.
    - Brakes let go sooner once openpilot is done braking.
    - Car and distance bars no longer show while parked.
    - Hands-on-wheel message is back on the dash; no more chime with no message on cars without a head-up display.
- **Volkswagen ID.4 (MEB).**
    - Stock ACC is back and is the default; turn on Alpha Longitudinal for openpilot longitudinal.
    - Speed limit read from the car's sign recognition; Speed Limit Assist works on stock ACC.
    - Driver assist button turns steering on and off.
    - openpilot stops accelerating while the car's emergency braking is active.

## 2026.11.21-22 (2026-11-21)

Synced with openpilot of 2026-11-20.

- comma 3X: fixed “Low Communication Rate” errors caused by openpilot’s UI refactor.
- **openpilot changes.**
    - New driver monitoring model.
    - Gentle slowdown for upcoming curves.
    - Aggressive personality accelerates quicker again; here only with Set Speed Assist off.
    - Fixed false excessive actuation alerts.
    - comma 4: lane-wide stop bar; the wheel starts centered.
- **[Slow for Curves](../features/smart-cruise.md).**
    - zoompilot's curve planning now runs on every openpilot longitudinal car, not only Mazda.
    - Banked curves are taken a little faster, off-camber ones slower.
- [Set Speed Assist](../features/alpha-longitudinal.md#set-speed-assist): gentler pickup when engaging and when returning to your set speed.
- [Auto lane change](../features/lane-changes.md): fixed so it only changes one lane per blinker cycle.

## 2026.11.19-20 (2026-11-19)

Synced with openpilot of 2026-11-15 and sunnypilot of 2026-11-14. Updating installs AGNOS 20.6.

- **New features.**
    - [Curve Speed](../features/smart-cruise.md) under Slow for Curves: Gentle, Normal or Sporty.
    - Smooth Big Model, on by default: calms big model wiggle on straight roads.
    - [Speed Limit source](../features/speed-limit-assist.md#choose-a-source) is now Auto, Car or Map. Auto follows the car's sign and fills in from the map.
- **[Set Speed Assist](../features/alpha-longitudinal.md#set-speed-assist).**
    - Smoother, less overshoot; eases off the gas as you near your set speed.
    - Coasts more toward curves and slowing cars.
    - Follows the driving personality: gentler on Relaxed, quicker on Aggressive.
    - No onroad indicator; home and the switch alert show its state.
- **Lead Forecast.**
    - Now covers radar leads, braking earlier behind slowing traffic.
    - Pulls away sooner when the car ahead leaves a stop.
- **comma 4.**
    - Side panel on the left, green wheel when engaged, night mode (openpilot).
    - Stop bar for planned stops with no car ahead, alerts popup (openpilot).
    - Steering-only shows the green wheel and torque bar; cruise-only dims the wheel.
    - Longitudinal icons are hidden unless longitudinal is initialized and active.
- **Mazda.**
    - Sun glare on the stock camera no longer shows “LKAS Fault: Restart the Car”.
    - Real power steering faults alert about 5 s sooner.
    - Alpha longitudinal: less throttle lag, quicker launch from a stop.
    - CX-5 diesels with SH56 engine and SH52 transmission firmware recognized.
- **Toyota.**
    - Speed Limit Assist works at any set speed and never exceeds it; tap gas to keep your current speed.
    - Fixed hard braking and stopping short behind a slowing car with Speed Limit Assist on.
- **Hyundai and Kia (sunnypilot).**
    - New cars: Kona 2024-25, Sonata (Hybrid) 2024-26, Tucson Hybrid 2025-26, Carnival Hybrid 2025-26, Niro Plus EV 2024.
    - CAN FD ccNC/ccIC with camera SCC: alpha longitudinal; fixed cruise buttons on alternate-button cars.
- **chestnut and [jetlink](../jetlink/index.md).**
    - chestnut tested on hardware; the big model downloads when one connects, and home shows progress.
    - No more ~1 s stall on the small model if the big model fails mid-drive.
    - jetlink uses its own model index; a jetlink cable is no longer mistaken for a chestnut.
- **Fixes.**
    - “TAKE CONTROL IMMEDIATELY: locationd Temporary Error” from a single dropped camera frame.
    - Speed Limit Assist not turning on reliably on some cars.
    - VW ID.4 and Born: Enforce Torque and NNLC removed; they broke steering.
    - Small Model Steer removed; openpilot's low speed lateral has improved.
    - sunnylink: Lane Center Assist can be turned on with the Default model.

## 2026.11.02-18 (2026-11-02)

- **[Set Speed Assist](../features/alpha-longitudinal.md#set-speed-assist).** Reaches your set speed and following distance at stock cruise pace. On by default with alpha longitudinal.
    - Hold the distance button, long press home on the comma 4, or tap the onroad button on the 3X to switch it.
    - Replaces Speed Assist and Lead Follow Assist. Chill mode is gone, as in openpilot.
- **[Lane Center Assist](../features/lane-center.md) (alpha).** Keeps the car centered in its lane, with a gauge under the torque bar. Off by default, in Models.
- **Mazda.**
    - Alpha longitudinal: smoother acceleration, earlier braking, fewer downshifts, quicker launches, faster start after ignition.
    - Easier to override steering, same feel at every speed.
    - 2017 Mazda 3 2.5 L and non-US 2026 CX-5 recognized automatically.
    - A camera fault no longer shows as LKAS off.
- **Steering.**
    - MADS settings are now When to Steer, under Steering.
    - Road edge lane change block: new silent option.
- **comma 4.**
    - Alpha longitudinal and Set Speed Assist live in Cruise, with icons on the home screen.
    - Models adds lane turn desires, steer delay and camera offset.
    - On/off toggles fold into their value pickers; off shows a grey pill.
- **comma 3X.** comma 4 driver monitor and follow distance indicator, optional confidence ball (Visuals).
- **Toyota TSS2.** Smooth Longitudinal (alpha).
- **[jetlink](../jetlink/index.md).**
    - Pick big models on the comma, jetlink or sunnylink; a pick on the comma stays picked.
    - The comma no longer downloads models jetlink already has.
    - The small model steers below 11 mph (Models).

## 2026.10.16-16 (2026-10-16)

- **Fixes bugs.**
    - Fixes “sunnypilot unavailable” for AUS/NZ Mazdas.
    - comma 3X: plugging a laptop in for jetlink no longer reboots the comma.

## 2026.10.15-15 (2026-10-15)

- **[jetlink](../jetlink/index.md) support!**
    - Run big models on a Mac, Jetson, NVIDIA Linux PC, iPhone/iPad or Android phone &lt;3
    - Turn on: Settings > Models > Jetlink.
- **Cruise.**
    - **Automatic cruise-button control:** ICBM starts when a feature needs it; its toggle is removed.
    - **Slow for Curves:** Smart Cruise is renamed to Slow for Curves: Vision and Map, and further tuned for Mazda.
    - **One Cruise menu:** Alpha longitudinal, Experimental Mode and Dynamic Experimental Control are now together under Cruise (comma 4: Cruise > Alpha Long; comma 3/3X: top of Cruise). The home screen experimental mode button opens them.
    - **Speed Limit Assist:** The confirmation names the new speed (“Press - for 45 mph”, “Adjusting to 45 mph”), and only shows when your cruise speed will actually change.
- **Steering.**
    - **Speed-dependent learning:** Runs with Self-Tune; its separate toggle is removed.
    - **Tune versions:** Small and big models each have their own tune.
    - **Lane Change Smoothing:** Fixed.
    - **Torque bar (Mazda):** Fixed it not turning amber before the steering limit is reached.
- **Startup.**
    - “Driving Model Loading” shows while the model starts, instead of communication alerts.
    - Fewer Controls Mismatch alerts.
    - comma 3X: a slow boot no longer blocks engaging for the whole drive.
    - Fixed a rare frozen screen at startup.
    - New zoompilot boot logo.
- **comma 4.**
    - Long-press a setting for help.
    - A toggle another setting overrides shows a grey pill instead of green.
    - Software says “update ready, scroll to install” once an update is downloaded.
    - Manage eSIM profiles under Network.
- **Mazda.**
    - **Highway curves:** A new Slow for Curves tune replaces Decel Overshoot, matching Mazda cruise braking to reduce early or excessive slowdowns.
    - **Curve slowdowns:** Planning uses the whole model path for smoother slowing and earlier speed recovery. Speed-limit prompts no longer delay curve slowdowns.
    - **Nav speed limits:** The speed limit is read from the nav unit when the camera sees none.
    - **ON button:** Pressing ON while cruise is in standby turns steering back on.
    - **2022 CX-5:** Improved steering tune, and steering starts from learned values.
    - **Older Mazdas:** Including the 2012-16 CX-5, they can now steer on the stock EPS above 45 kph. Untested on these cars, feedback welcome.
- **Alpha longitudinal only.**
    - **Lead braking:** Brakes sooner for a slowing car (openpilot #37824).
    - **Speed Assist:** Optional, off by default. Raises Experimental Mode speed toward the set speed on clear roads and eases off for curves. [How it works](../technical/experimental-mode-assists.md).
    - **Lead Follow Assist:** Optional, off by default. Closes excess following distance behind a steady car, within chill-mode limits. [How it works](../technical/experimental-mode-assists.md).
    - **Red lights:** Reduced creeping after stopping.
    - **CX-9 and other Mazdas without Auto Hold:** Fixed alpha longitudinal. Stops release and resume again.
    - **Distance Controls:** Both follow distance buttons now work for driving personality (closer = aggressive, farther = relaxed).
    - **Auto High Beams:** Fixed when using alpha longitudinal.
    - **Lead car icon:** Steadier on the dash.
    - **Remain parked:** Shows right away at startup.
    - **Cruise settings remembered:** DEC, custom ACC increments and Slow for Curves choices survive changes to Alpha Longitudinal.
    - **Speed-Limit Assist:** Automatically uses cruise-button control to change the dashboard set speed.
- **TJA button Mazdas.**
    - Fixed steering deactivating after a TJA press.
    - Pressing TJA no longer leaves MRCC armed.
    - Added a white steering wheel cluster icon when zoompilot steers with cruise off.
    - Restored chimes for cruise engage and disengage, and when turning on TJA steering during cruise.
- **Other cars.**
    - Toyota, Hyundai, Honda, Rivian and VW learn steering at every speed.
    - Rivian, Tesla: main cruise engages steering again.
    - No “Steering Blocked by Panda Safety” when you re-engage.
    - Chrysler CUSW: no ICBM, since the car only accepts cancel and resume.
- **General updates and fixes.**
    - **Lane Keep Off:** Dash and infotainment buttons now disable steering but keep cruise control, with a “Lateral Disabled, LKAS is off” alert.
    - **False Alerts:** Fixed “Steering Assist Temporarily Unavailable” showing when lane-keep is off, and Posenet or locationd alerts while the model is not running.
    - **Main Off:** Turning cruise main off at a stop, on the brake, reliably turns steering off.
    - **Wheel Cancel:** Pressing cancel on the wheel no longer switches cruise off. RES resumes as normal.
    - **Export Mazdas:** Added fingerprinting for CX-5 and CX-9 (JM7 VINs).
    - **NZ & AUS:** zoompilot set speeds now match the dash and speed limit displays.
    - **Sunnylink:** Fixed backup and restore reading garbage setting names. Alpha longitudinal is read-only on sunnylink web.
    - **Upstream sunnypilot:** Added refresh and clear-cache buttons, fixed the Models UI freezing, and fixed the camera offset.
    - **Upstream openpilot:** New alert icons. Steering picks up the current curve when it engages.

## 2026.09.12-14 (2026-09-12)

- **Adjustments to address LKAS errors.**
- **TJA switched off fully.** On cars with TJA/CTS, zoompilot now switches off TJA fully so it doesn't take over when you disengage zoompilot. This also addresses related “Front Camera System Malfunction” errors.
- **More Mazdas.** Added 2023 CX-8 support and 2012-16 CX-5 alpha longitudinal support with a compatible steering rack swap. Older Mazdas now appear in the car picker.
- **TJA button setting in sunnylink.** You can now change the “TJA button” setting through sunnylink.
- **Alpha longitudinal only.**
    - **Fixes for not being able to engage after a restart or force offroad.**
    - The alpha longitudinal toggle is offroad only, to avoid cruise lockouts and dash errors.
    - A new startup alert tells you when alpha longitudinal is ready.
    - If you pull away before setup finishes, it will try to enable again at the next stop.
    - Added support for older G46L radars with a compatible steering rack swap. Lead detection uses the camera.

## 2026.09.07-13 (2026-09-07)

- **Fixes bugs.**
    - Fixes the install for comma 3X users. Upstream sunnypilot stopped prebuilding the camera warps for the 3X during the Chestnut changes.

## 2026.09.07-12 (2026-09-07)

- **Fixes bugs.**
    - Enables the full zoompilot steering enhancements for users without a steer-to-zero EPS.
    - Fixes the “Posenet Speed Invalid” error some users had on new installs. This is an upstream sunnypilot bug.
    - Upstream sunnypilot Chestnut fixes.
    - Fixes the “Controls Mismatch: Lateral” error when enabling alpha longitudinal with brake pedal presses.

## 2026.09.05-11 — New steering tune, Smart Cruise reimplemented, Alpha Longitudinal stop-and-go fixed (2026-09-05)

I feel like this is the most smooth and clean release yet. I'm very proud of the improvements and recommend anyone be on the latest release.

- **Speed-dependent torque tune v2 is the default.** Rewritten on the v0 base. It turns in earlier for curves and reduces oscillations and micro-adjustments on the highway. v0 and v1 are unchanged if you prefer them.
- **Mazda torque limits in openpilot.** The controller follows the EPS's measured torque ceiling at each speed and winds down at the rate the EPS accepts. More torque at low speed, steadier steering on the highway.
- **Lane Change Smoothing.** New toggle under Steering settings. Lane changes are slower and smoother, with a configurable pace. Off by default.
- **Smart Cruise Vision reimplemented.** A new solver plans the slowdown for the whole curve from the model path and the map. It slows earlier, reaches the target speed at the apex more accurately, and returns to your set speed sooner. It also corrects the model's under-read of curves far ahead and no longer commits to false slowdowns on highway bends.
- **Deceleration Overshoot front-loaded.** The extra deceleration is requested at curve entry, where the stock cruise is slowest to respond.
- **ICBM restores your set speed sooner.** After a curve or a speed zone the dash is walked back within about a second. A press of yours hands control back at once, and a speed limit prompt can no longer bank an overshoot.
- **TJA button as the MADS switch.** New toggle under Steering, MADS. When on, the wheel's TJA button is the only steering switch and MRCC main only controls cruise. Off by default.
- **Fixed the camera's LKAS error.** Pushing against the wheel at low speed could get the torque command rejected by the panda until the EPS gave up and the camera faulted. The controller and panda now agree on the limits.
- **Fixed steering engaging on its own at startup.** MADS armed lateral before the panda did, which also dropped steering for two seconds with an LKAS error. Both arm on the same frame now, steering disengages when MRCC main is turned off, and you get a warning if the panda has not armed.
- **Fixed the false “Steering Assist Temporarily Unavailable” on launch.** A brisk pull-away from a stop no longer trips the alert.
- **Alpha longitudinal only.**
    - **Stop-and-go resumes on its own.** Two root causes fixed. The car reported a stock cruise standstill under openpilot longitudinal, which pinned the controller in stopping forever, and the resume pulse carried a bad checksum that faulted the camera every time. The car now pulls away when the lead departs, without the SCBS warnings afterwards.
    - **Smoother acceleration.** Throttle builds at close to the stock rate, lifts off gently, and uses the same ceiling as stock at each speed. The harsh push-off is gone, and the pull-away from a hold is gentler.
    - **Cruise arms on a driver button only.** openpilot no longer arms cruise by itself after the radar hand-back.
    - **The toggle applies at a standstill.** Flipping alpha longitudinal or force offroad while rolling used to take the device offroad under a moving car.
    - **Stock camera frames pass through when disengaged.** The dash behaves like stock while openpilot is off.
    - **Offered on any Mazda with the 2022-25 CX-5 EPS.** Not just the CX-9 swap. The pre-2021 CX-9 is excluded.
    - A full review of the longitudinal stack: radar hand-back, hold release and fault handling are all more robust.
- **Device.**
    - Fingerprinting is VIN-first. Export VINs fall back to the engine and EPS firmware.
    - Steering Arc and Display Turn Signals are hidden on the comma 4, where they do nothing.
    - Force offroad follows upstream again, and a noisy ignition signal no longer flickers the device on and off road.
    - The torque pickers show the value that is actually set.
    - No more offline update nags.
- **Synced sunnypilot as of 2026-09-03.** See the [sunnypilot docs](https://docs.sunnypilot.ai).
    - **Initial support for Chestnut and big models.** The eGPU's big model downloads and runs next to the on-device model, with a fallback to the small model when the big one is not ready, an alert when it is, and an eGPU icon in the sidebar and on the home screen.
    - **Model Selector upgrades.** Your selection is kept per catalog when Chestnut is plugged or unplugged.
    - Downloaded maps can be deleted from sunnylink.
    - The sunnylink pill moved and was restyled in comma 4 settings.
    - Scrolling labels run at the right speed on non-60 Hz screens.
    - Two openpilot syncs: UI cleanups and Chestnut power fault logging.

## 2026.09.05-10 — New steering tune, Smart Cruise reimplemented, Alpha Longitudinal stop-and-go fixed (2026-09-05)

Shares the [September 5 release notes](#20260905-11-new-steering-tune-smart-cruise-reimplemented-alpha-longitudinal-stop-and-go-fixed-2026-09-05).

## 2026.09.05-9 — New steering tune, Smart Cruise reimplemented, Alpha Longitudinal stop-and-go fixed (2026-09-05)

Shares the [September 5 release notes](#20260905-11-new-steering-tune-smart-cruise-reimplemented-alpha-longitudinal-stop-and-go-fixed-2026-09-05).

## 2026.08.25-8 (2026-08-25)

- **Fingerprint Mazdas on VIN and EPS.** Supports more Mazda models more reliably by using the VIN for fingerprinting. EPS fingerprinting determines whether an EPS-swapped car can steer to zero. By [@mzdnick](https://github.com/mzdnick).
- **zoompilot branding in the UI.** By [@mzdnick](https://github.com/mzdnick).
- **Speed-limit assist on metric cars.** Fixed reading speed limits on cars set to km/h.
- **Updated speed-dependent torque seeds.** Refreshed the seeds using the latest learned values from a tuned CX-5. Self-tune may converge a little faster now.
- **Comma 4 toggles for new sunnypilot features.** Screensaver and road edge lane change.
- **Synced sunnypilot as of 2026-08-24.** See the [sunnypilot docs](https://docs.sunnypilot.ai).
    - **Block lane changes at road edge.** Prevents a lane change from activating when the road's edge is detected.
    - **Jerk-aware steering.** A torque controller that tries to solve for jerky steering. This doesn't seem to improve anything for Mazdas; it hurts performance because speed-dependent torque already solves for this.
    - **Support for comma's chestnut eGPU.**
    - The driving path changes color with what the car is doing and keeps its width when you override with gas or steering.
    - The “openpilot unavailable” flash at startup is fixed.
    - New screensaver function.
    - Switching models no longer asks to reset calibration.
    - AGNOS 19.6.
- **Alpha longitudinal only.**
    - Improved stop and go, but not totally fixed. Cruise may disengage after stopping for a lead car.
    - The bogus “Cruise Fault: Restart the Car” on a cold start is gone. The fault alert now only fires when the radar genuinely drops out mid-drive.
    - Fixed canceling cruise whilst braking. Thank you [@mzdnick](https://github.com/mzdnick).
    - Alpha longitudinal enabled on EPS-swapped models (CX-9).

## 2026.08.02-5 — Alpha longitudinal handoff (2026-08-02)

More reliable handoff when you override acceleration with the pedal, and more reliable stop and hold.


## 2026.08.01-4 — First release on the zoompilot channel (2026-08-01)

zoompilot has its own home, its own build, and the biggest batch of changes yet.

- **New home, new install URL.** The fork lives at zoompilot/zoompilot and installs from `zoompilot/main`. If you are already running zoompilot you don't need to do anything: your device repoints itself on its next start.
- **Prebuilt releases.** Every release is built ahead of time on a real comma device, so installing no longer means sitting through the better part of an hour of compiling.
- **Alpha longitudinal on the CX-5.** openpilot can drive the gas and brakes on the CX-5 2022-25. Read section 05 first: it shuts the stock radar down, which takes automatic emergency braking and forward collision alerts with it.
- **Torque control out of the box.** Fresh installs on Mazdas with a 2022-25 CX-5 EPS arrive with torque control, self-tune, and speed-dependent self-tune already on.
- **Fresher steering seeds.** The CX-5 2022 starting values come straight off a real car's learned data, so a new install steers like a tuned car much sooner.
- **Cruise buttons, rebuilt.** The speed you set is the speed you get back after every curve and speed zone, down to the exact number. Confirming a speed limit is one tap and the answer sticks. Press a button mid-adjustment and zoompilot hands control straight back. Big changes hold the button down the way you would.
- **Cruise features under one roof.** Speed-limit assist and smart cruise now work the same way whether the stock radar or openpilot has the gas and brakes, and a speed limit prompt no longer nudges your set speed while you are still deciding.
- **Latest sunnypilot and openpilot.** New alert sounds and softer driver monitoring nags. Lane changes arm right away if your blinker is already on. Map-based curve slowdowns are more accurate, map hiccups no longer trip false warnings, the false NO PANDA flash on screen wake is gone, and you can switch software branches from the device screen.
- **Leaner install.** Setup no longer downloads a 1.8GB driving model the device never uses.

## 2026-07-04 — Smart cruise and EPS swaps

Curve slowdowns get usable, and older Mazdas join in with a swapped-in CX-5 motor.

- **Smart cruise decel overshoot.** New alpha toggle. The Mazda ECU is slow to obey a lower set speed, so this asks for more than the model wants and gets the deceleration the curve needs.
- **ICBM fixes.** Fixed set-speed desync with the stock ECU and the target-chasing oscillation. Button presses are suppressed while you press yours, and pacing adapts to how far the target is.
- **EPS swap support.** A 2022-25 CX-5 steering motor in an older Mazda fingerprints by its firmware and steers to a stop.
- **Upstream sync.** Merged sunnypilot master and the opendbc upstream into zoompilot.

## Upstream release notes

zoompilot syncs from sunnypilot and openpilot. Their release notes live
in the repository:

- [`RELEASES.md`](https://github.com/zoompilot/zoompilot/blob/main/RELEASES.md) —
  upstream openpilot release notes
- [`CHANGELOG.md`](https://github.com/zoompilot/zoompilot/blob/main/CHANGELOG.md) —
  zoompilot release notes, then upstream sunnypilot's

