# SimFleet

**A Windows companion for Microsoft Flight Simulator 2020 and 2024: manage your Community folder, log every flight automatically, and keep a maintenance log whose failures show up in the aircraft.**

[![Latest release](https://img.shields.io/github/v/release/Daniiel18/SimFleet?label=download&color=2563eb)](https://github.com/Daniiel18/SimFleet/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D6)](#requirements)
[![MSFS](https://img.shields.io/badge/MSFS-2020%20%7C%202024-1e88e5)](#requirements)

SimFleet is closed source and runs with a licence linked to your Google account. This repository only holds the releases, the release notes and this page.

**Current version: 11.2.0** · [release notes](https://github.com/Daniiel18/SimFleet/releases/latest)

---

## What's new in 11.2.0

- **TechLog's official API**: with TechLog 2.3.9 or later, SimFleet pairs once (you press Allow in TechLog) and sees every aircraft as TechLog does, loaded or not. Orders for aircraft not loaded wait in TechLog's Planner and are charged when TechLog finishes them.
- **Your airline's schedule**: Finances → airline → Schedule. Base and network, where each aircraft is, and dated weeks you can generate, copy or fill by hand; each leg is marked flown once you fly it.
- **Used aircraft and wear per aircraft** in SimFleet's own Tech Log: aircraft can arrive with an age or with hours and cycles, and each can have its own wear rate.
- **New Service page**: each consumable on its own card with its dispatch minimum, a level you can set by hand and a history in words of every change.
- **Flight timeline**: bank and pitch at liftoff, touchdown and below 500 ft, and a timeline of seat belts and squawk in the FlightBook evaluation.
- **Lights that don't deduct**: exterior lights can stop costing points; the FlightBook still notes which one was missing.
- **Registration change mid-flight**: the flight stays on the aircraft you started with and SimFleet asks whether to move it.

## What's new in 11.1.1

- **Updates reopen SimFleet reliably**: if Windows still held SimFleet's file when it closed to update, the old version stayed and SimFleet took a minute and a half to reopen. The installer now waits for the file, and SimFleet installs again if needed.
- **AMD Adrenalin fix no longer interrupts flights**: Adrenalin takes any program the sim starts (GSX, Fenix's displays, ChasePlane…) for the sim. SimFleet now recognises them all, says nothing mid-flight and repairs Adrenalin only after they have all closed.
- **The AMD Adrenalin option only on AMD cards**: hidden on PCs whose sim runs on NVIDIA or Intel Arc.

## What's new in 11.1.0

- **Weather on the In flight map**: rain radar, satellite clouds, the departure and arrival METAR, the SIGMETs in force, the OFP's wind at each fix and pilot reports of turbulence and icing. Point at any of them to read it.
- **The GSX card follows the services** you call in GSX (SimFleet no longer calls them), each with a bar that keeps moving.
- **Liveries by aircraft**: every installed livery with its registration and airline logo, grouped by maker and aircraft.
- **Focus keeps sceneries and aircraft whole**: a scenery's pieces and whatever came in one download go on and off together.
- **Addons with their own installer** are kept whole, with the author's steps and a button to run the installer.
- **Your SimBrief OFP arrives by itself**, with the sim closed too.
- **More airline logos**, and the folded In flight card shows the logo, registration and gate.
- **Licence notices**: a week before your licence ends, SimFleet tells you and lets you ask for an extension.
- **Fixes**: no landing OSD on the takeoff roll, Re-check in the bell looks again for every update, a roomier FlightBook flight editor, clickable Most flown regions, and friends' photos load only once.

## What's new in 11.0.6

- **No more KBFI departure from the sim menu**: the MSFS 2024 menu scene is no longer taken for your flight.
- **Fenix registrations from TechLog** when the livery gives the sim none, also for flights already saved.
- **Squawk** read right in MSFS 2024.

## What's new in 11.0.5

11.0.3 and 11.0.4 were withdrawn; everything they brought is in 11.0.5:

- **Call GSX services from SimFleet**: every GSX service is a button on the In flight screen, with its progress bar and what TechLog says is missing.
- **The In flight card folds** to one line and no longer scrolls.
- **Friends see your OFP before departure**, and a new OFP appears by itself.
- **Best Landings** cards show the airport again; **transpacific flights** are framed the short way in the FlightBook.
- **GSX card levels and fuel**: levels from SimFleet's own Tech Log too, and the fuel on board against the OFP at any time.
- **Sturdier AMD Adrenalin check**: a check that could not run is tried again within minutes.
- **Desktop notices open where they belong** when you click them.
- **GSX services finish in SimFleet too**: water, lavatory and cleaning follow GSX's live state, and the Tech Log is refilled as soon as GSX finishes.

## What's new in 11.0.2

- **Signing out stays signed out**: SimFleet no longer returns to the home screen on its own right after you sign out.
- **No more «state not managed … license_status»** error on start.
- **Each account has its own photo.**

## What's new in 11.0.1

- **Each account keeps its own data**: signing in with another account opens that account's own profile (flights, name, photo, friends, finances, settings) instead of the previous pilot's. Signing back in brings yours back; nothing is deleted.
- **One Drive backup per account**, even when two accounts share a Google account.
- **Confirmations ask again** before signing out, resetting settings or deleting backups and flights.
- **Adding a friend** no longer crashes the interface.
- **Donate** button in the sidebar.

## What's new in 11.0.0

- **Friends and Crew VS.** Every pilot has a friend code. With your friends you see who is flying right now, their latest flight and your Crew VS duels, all at once on the In flight screen.
- **Flight autosave.** SimFleet saves your flight in the air every few minutes; if the simulator closes mid-flight you can resume from the latest save.
- **Report a problem** from the app, with a screenshot and optional logs, and follow it in «My reports», where you can talk with the developer.
- **GSX live:** each GSX service (catering, fuel, boarding, pushback…) shows as requested, in progress or completed.
- **AIRAC revisions:** a notice when Navigraph publishes a new revision of the cycle you have installed.
- **Accelerated flights** are recorded normally and marked in the FlightBook.
- **Sign out** from the app; licence changes apply at once; real flights (OpenSky) can be turned on or off.
- Fixes: MSFS gates at airports without a GSX profile, phase names, aircraft type names, and more.

Earlier versions: see [all releases](https://github.com/Daniiel18/SimFleet/releases).

## Download

Get **`SimFleet_<version>_x64-setup.exe`** from the [latest release](https://github.com/Daniiel18/SimFleet/releases/latest). Each release also lists the installer's SHA-256 checksum.

## Features

**Community folder**
- Enable or disable add-ons in place (nothing is moved), save sets of add-ons and switch between them.
- Installs local archives (ZIP, 7z, RAR) by drag and drop into the right simulator's Community folder.
- Add-on updates, documentation, scenery conflicts, MSFS 2024 `Content.xml` manager and cache optimizer.

**Flying**
- **FlightBook:** every flight logged automatically through SimConnect: route, track, phases, landing rate and score.
- **In flight:** your OFP and the live flight on a map with weather layers (rain radar, satellite clouds, METAR, SIGMETs, route winds and pilot reports) and the GSX services as they run.
- **Best Landings:** records the touchdown and keeps the clip with its thumbnail; plays inside the app.
- **Tech Log:** wear of each part by flight hours, cycles and how the aircraft was flown. On the **Fenix A319/A320/A321** and the **PMDG 737 and 777**, failed parts appear as real failures in the aircraft and go away when repaired.
- **Hangar and economy:** fleet analytics, maintenance costs and an airline balance built from your flights.

**Integrations**
- SimBrief (flight plans and dispatch), GSX Pro, TechLog, Discord status, optional Google Drive sync to your own Drive.
- AMD Adrenalin for MSFS: keeps the recording microphone, the MSFS detection, your saved graphics settings and your GPU tuning (voltage, power, fan curve), and offers a recommended tuning for AMD cards on factory values.

## Requirements

- Windows 10 or 11, 64-bit, with the Microsoft Edge WebView2 Runtime (included in current Windows).
- Microsoft Flight Simulator 2020 or 2024 (Steam or Microsoft Store).
- A Google account and an active SimFleet licence (see [Licence and sign-in](#licence-and-sign-in)).
- Optional: GSX Pro, a SimBrief account, Google Drive for sync, an AMD card with Adrenalin for its tools.

## Install

1. Download the installer from the [latest release](https://github.com/Daniiel18/SimFleet/releases/latest).
2. Run it. The installer is not code-signed, so Windows SmartScreen may warn the first time: choose **More info → Run anyway**.
3. Open SimFleet, sign in with your Google account, and pick your simulator on the first start.

## Updating

SimFleet checks this repository's latest release when it starts and every 15 minutes, and offers to install it. It installs an update only when the installer matches the SHA-256 checksum GitHub publishes for it. Only the release information is requested; nothing about you is sent. Automatic checks can be turned off in Settings › General (Look for app updates).

## Settings worth knowing

- **Failures in the aircraft** (Settings › Flight & sim › Maintenance): on by default. PMDG failures need PMDG's licence accepted once inside SimFleet.
- **AMD Adrenalin** (Settings › Flight & sim): Windows asks once for permission, because AMD only lets its service be closed with administrator rights. "Save my settings" keeps both your MSFS graphics settings and your GPU tuning; a change you make in Adrenalin on purpose is never undone, save it again to keep it.
- **Desktop notices** (Settings › General): small notices over the sim when a download finishes or something fails while SimFleet is in the background; they can be turned off.

## Troubleshooting

- **No flight is being logged:** start MSFS first, then check the connection badge at the top of SimFleet.
- **PMDG failures do not appear:** the right CDU must have power; SimFleet waits while you are typing in it.
- **Anything else:** open Settings › Folders & backup › Folders › Logs and attach the latest `simfleet.<date>.log` to your issue.

## Known limitations

- Failures in the aircraft are only for the Fenix and the PMDG 737 and 777; other aircraft keep the Tech Log without failures, because they have no public interface for it.
- If TechLog is installed, it manages the failures and SimFleet stays out.
- GPU tuning is for AMD cards only. On the RX 6000 series the voltage can't be set through AMD's API, so only the power limit and the fans are tuned.
- With the Fenix, a flight autosave brings back the position but not the cockpit: the Fenix keeps its state outside the sim and loads its ground panel state.
- Windows only.

## Support

Open an [issue](https://github.com/Daniiel18/SimFleet/issues) with your Windows version, your simulator (2020 or 2024, Steam or Store), the SimFleet version and the steps to reproduce.

## Licence

Closed source, all rights reserved; using SimFleet needs an active licence. See [LICENSE](LICENSE.txt). SimFleet is not affiliated with Microsoft, Asobo, Fenix, PMDG, FSDreamTeam, SimBrief or AMD; all trademarks belong to their owners.
