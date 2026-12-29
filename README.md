# iOS Carrier Alias

Change the carrier name your iPhone shows to anything you like, on one or two lines. Built into [Cyanide Terminus](https://github.com/kolbicz/Cyanide-terminus), so it needs no jailbreak.

| Version | Based on | Tested on | iOS supported by Cyanide |
| --- | --- | --- | --- |
| 1.0.0 | Cyanide 2.0.8 (Beta 6) | iPhone 18 Pro Max, iOS 27.0.1 | 27.0 to 27.2.1, [selected models](SUPPORT-MATRIX.md) |

- **Only the label changes.** Carrier selection, signal, service and eSIM settings are untouched.
- **Names follow the carrier, not the SIM slot**, so they are designed to stay right when eSIMs trade places.
- **Nothing permanent.** Changes live in memory, and a respring brings the real names back.

> **Back up first.** Cyanide modifies the running system, so a run can crash or restart your iPhone. Keep Cyanide open and the screen on until it says the run is finished.

## Install

1. Download the IPA from [Releases](https://github.com/vishalvinjapuri/ios-carrier-alias/releases/latest).
2. Install it with Sideloadly, signed with your own Apple ID. If you already sideloaded Cyanide, use the same Apple ID and bundle ID to update it in place.

This is a modified copy of the whole Cyanide app. Updating to an official Cyanide version without Carrier Alias removes the tweak.

## Use

1. In Cyanide, turn on **Carrier Alias** and run. The first run finds your carriers and changes nothing.
2. Open the tweak's settings, tap **Edit Names…** and type a name for each carrier. **Add Carrier…** covers a SIM that isn't active.
3. Run again to apply.

**Use Real Name** undoes one carrier. Turning the tweak off and running again restores them all.

## Build

Requires a Mac with Xcode and an iOS SDK.

```sh
git clone https://github.com/vishalvinjapuri/ios-carrier-alias.git
cd ios-carrier-alias
./build.sh
```

The unsigned IPA is written to `build/Cyanide.ipa`. Run the tweak's tests with `tests/carrier-alias/run.sh`.

The tweak itself is in [`Cyanide/tweaks/carrier_alias.m`](Cyanide/tweaks/carrier_alias.m) and [`Cyanide/CarrierAliasViewController.m`](Cyanide/CarrierAliasViewController.m).

## Limits

- Run it again after a respring. A line may also need it after its eSIM is turned off and on.
- If both lines report the same network name but show different brands, nothing is changed, because they can't be told apart.
- Other devices, other iOS versions and swapping eSIMs on a phone are untested.

## Credits and license

Cyanide is by [kolbicz](https://github.com/kolbicz) and the contributors credited in [its README](CYANIDE.md). This repo adds Carrier Alias, first published December 29, 2026, and is also [proposed upstream](https://github.com/kolbicz/Cyanide-terminus/pull/231).

[AGPL-3.0](LICENSE), like Cyanide. Parts from Terminus and others keep the licenses listed in [CYANIDE.md](CYANIDE.md#license). Not affiliated with Apple or any carrier.
