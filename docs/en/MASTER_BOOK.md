> [Manuals](_index.md) · Discover · **Public alpha** · [Français](../MASTER_BOOK.md)

# First session on OrbitOne OS

For the first test record the SHA-256, boot mode (UEFI or BIOS) and `hardware qa` result. The commands in the [B1 through P3 guide](GLASS_B1_B2_P3.md) apply to development images.

[Release notes for 1.3.0-alpha.1](RELEASE_NOTES.md) · [All manuals](_index.md)

## Start in a virtual machine

Match the [ISO or IMG](../../README.en.md) to the firmware. Read the license, then configure a test account and [keyboard](AUTH_AND_JAMBAR.md). Record `version` and `profile status` before changing settings.

## Try the desktop or console

On Glass, open [Orbit Workspace](ORBIT_WORKSPACE.md). Test typing and saving a sample file. On Server, start with `commands` and press `q` to leave the pager. Review [persistence requirements](ZERO_TRUST_PERSISTENCE_PHILOSOPHY.md) before rebooting.

## Try the office applications on Glass

Use **F7** to create a sample in each application. Save, then reopen with **F3**. Compare text, calculation results, slides and appointments. Review exported copies before sharing them. Exports are unencrypted.

## Check network access

Use an isolated network to review the [configuration](services-configuration-guide.md). From a second machine, confirm access is denied initially, then test limited authorization and revocation with the [peer guide](LAN_ZERO_TRUST_PEER_AUTH.md).

## Record results

Use the [acceptance sheet](OrbitOne-Procedure-Installation-BareMetal-Client.md). Keep [VM results](QUALIFICATION_ORBITONE.md) separate from physical hardware observations.

**December 31, 2026 preview.** The [console with suggestions, App Center and battery indicator](GLASS_CONSOLE.md) are documented for development trials. The December 28 public images do not include these changes.
