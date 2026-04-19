# bitwarden-settings-very-manual-approach-settings

```plaintext
v1.20260419.1
```

Relevant as of `2026-04-18`

```plaintext
Bitwarden 2026.3.0
```

## Disclaimer

With these settings, advice ko lang is you have to very aware on manually adding and updating passwords with this. Makes Bitwarden isolated and slightly independent from the browser and the device.

There will be no autofill suggestions from the extension/service itself, however you can autofill using the context menu of the extension on PC.

ngl, for a regular user, these settings are basically a UX disaster, most people use password managers because they hate typing and remembering things, but trust me it'll pay off.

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

## Usage and Process

The way for TOPT/2FA will not be included.

## 1. Desktop Workflow (Chrome / Windows)

Since Bitwarden won't "pop up" or show icons in the boxes, you rely on shortcuts and context menus.

### 1.1 Signing Into a Saved App or Website

1. Navigate to the login page.
2. Press `CTRL + SHIFT + L`. Bitwarden will instantly fill your credentials into the fields. (If you have multiple accounts, press it again to cycle through them).
3. Right-click the username field -> Hover your cursor on `Bitwarden` -> `Autofill login` -> Click your account.

### 1.2 Changing a Password

1. Go to the "Change Password" section of the website.
2. Open the Bitwarden extension and find the existing login. Click the `Vertical three-dot icon` -> `Edit`.
3. Click the `Generate Password` (rotating arrows) icon.
4. Click `Select` and then `Save` the vault entry before you submit the form on the website.
5. Copy the new password from Bitwarden and paste it into the "New Password" fields on the site.
6. Click "Submit" on the website. You now know 100% that your vault is synced.

> [!TIP]
> You can take advantage of the Right-click context menu, where you can generate a password `Bitwarden` -> `Generate password (copied)`

### 1.3 Adding a New Account

1. `Bitwarden Extension` -> `+ New`
2. Manually type the Name, Username, and Generate a Password.
3. Hit `Save`
4. Use `CTRL + SHIFT + L` to fill the "Sign Up" page on the site.

> [!TIP]
> You can take advantage of the Right-click context menu, where you can generate a password `Bitwarden` -> `Generate password (copied)`

## 2. Android, iOS Workflow (Android, iPhone, iPad)

### 2.1 Signing Into an Saved App or Website

1. Open the app/site you want to log into.
2. Leave that app/site and `Open the Bitwarden App`.
3. Search for your login.
4. Copy the `Username`.
   - Switch back to the app -> `Paste`.
   - Switch back to Bitwarden -> Copy the `Password`
   - Switch back to the app -> `Paste`.

> [!TIP]
> If you are fast, copy both in Bitwarden first, then use your phone's clipboard feature to view and paste (though iOS doesn't have a native "History" like Windows + V, so the app-switch is usually safer).

### 2.2 Creating/Updating Entries

1. Always do the work inside the Bitwarden app first.
2. Create the entry, save it, and then copy the pieces over to the browser, safari or the app you are registering for.

> [!WARNING]
> Because `Ask to add item` and `Ask to update existing login` are tured off, if you don't do it manually first, it will not be saved.

## Extra Tip: Clipboard

With `Clear Clipboard` set to `Never`, you can do this on Desktop

1. Open Bitwarden.
2. Copy `Username`.
3. Copy `Password`.
4. Go to the website.
5. Press `Windows + V`.
6. Select the Username. Tab. Press `Windows + V`. Select the Password.
7. This allows you to "extract" everything you need from the vault in one go, so you don't have to keep switching windows.

> [!WARNING]
> Since the clipboard never clears, remember to manually clear it or copy something else when you're done, so your password doesn't stay sitting on your clipboard.

## FAQ

### Why turn off autofill and prompt smart features? They're supposed to make our lives convenient

Autofills are notorious for being "hit or miss." Sometimes the "Fill" prompt appears then sometimes it doesn't, there are race conditions too, wherein sometimes I had that floating uncertainty if I had the password added or updated from the prompt or not unless I check it so imo it's best to not rely on them at all and instead copy and paste them manually so you 100% know what you did.

In my mind, a password manager should be a precise tool, not something that occasionally gets things wrong, this applies to any password manager out there I have tried.

A passwword manager's autofill and prompts will not be available 100% of the time, e.g., a website handles auth differently which every website certainly does, the password manager acting weird on certain apps, passwordless web and apps where you have single or social sign-on typically aren't saved, the smart features don't work because it's non-browser, outside its usual environment then as a result you find yourself sometimes ending up doing the manual way too, might as well make the manual way the default habit.
