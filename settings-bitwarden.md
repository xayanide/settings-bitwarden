# bitwarden-settings-very-manual-approach-settings

```plaintext
v1.20260419.0
```

Relevant as of `2026-04-18`

```plaintext
Bitwarden 2026.3.0
```

## Disclaimer

With these settings, advice ko lang is you have to very aware on manually adding and updating passwords with this. Makes Bitwarden isolated and slightly independent from the browser and the device.

There will be no autofill suggestions from the extension/service itself, however you can autofill using the context menu of the extension on PC.

## FAQ

### Why turn off autofill and prompt smart features? They're supposed to make our lives convenient

Autofills are notorious for being "hit or miss." Sometimes the "Fill" prompt appears then sometimes it doesn't, there are race conditions too, wherein sometimes I had that floating uncertainty if I had the password added or updated from the prompt or not unless I check it so imo it's best to not rely on them at all and instead copy and paste them manually so you 100% know what you did.

In my mind, a password manager should be a precise tool, not something that occasionally gets things wrong, this applies to any password manager out there I have tried.

A passwword manager's autofill and prompts will not be available 100% of the time, e.g., a website handles auth differently which every website certainly does, the password manager acting weird on certain apps, the smart features don't work because it's outside its usual environment then as a result you find yourself sometimes ending up doing the manual way too, might as well make the manual way the default habit.

## 1. Google Chrome

`Top-right extensions icon`

- pin `Bitwarden Password Manager`
- `Bitwarden Password Manager` -> `Settings`

### 1.1 Account Security

`Account Security` -> `Session timeout`

- set `Timeout` to `15 minutes` (default)
- set `Timeout` to `Lock` (default)

### 1.2 Autofill

`Autofill` -> `Autofill suggestions`

- turn off `Show autofill suggestions on form fields`
- turn off `Make Bitwarden your default password manager` (default)
- turn off `Always show cards as Autofill suggestions on Vault view`
- turn off `Always show identities as Autofill suggestions on Vault view`

`Autofill` -> `Additional options`

- turn on `Show context menu options` (default)
- turn off `Copy TOTP automatically`
- set `Clear clipboard` to `Never` (default)

### 1.3 Notifications

`Notifications` -> `Save to vault options`

- turn off `Ask to save and use passkeys`
- turn off `Ask to add login`
- turn off `Ask to update existing login`

### 1.4 Shortcuts

`CTRL + SHIFT + L` - Autofill the last used login for the current website

`CTRL + C` - Copy

`CTRL + V` - Paste

`Windows + V` - View clipboard history

## 2. Android / iOS

- `Bitwarden` -> `Settings`

### 2.1 Autofill

- turn off `Autofill` -> `AUTOFILL` -> `Autofill services`
- turn off `Autofill` -> `AUTOFILL` -> `User accessibility`
- turn off `Autofill` -> `ADDITIONAL OPTIONS` -> `Copy TOTP automatically`
- turn off `Autofill` -> `ADDITIONAL OPTIONS` -> `Ask to add item`

### 2.2 Other

- set `Other` `Clear clipboard` to `Never` (default)
