# Account Manager

The Account Manager is back, redesigned. Save your Roblox accounts and launch straight into the one you pick - with a switching mechanism rebuilt to be safe and predictable.

## Adding an account

1. Open **Onyxstrap → Settings → Accounts → Add account**.
2. Click **Log in with Roblox** and sign in once in the embedded browser (2FA and CAPTCHA handled by Roblox's own page), or paste a `.ROBLOSECURITY` token manually.
3. Onyxstrap verifies the session with roblox.com and saves the account - token encrypted with Windows DPAPI, no plaintext on disk.

## Launching as an account

Open the **Accounts** page and press **Launch** on the account you want (or use the launch menu's account list). Every launch carries its own account selection - there is no global "active" state to fall out of sync.

How it works, technically: Onyxstrap re-validates the saved session with roblox.com, mints a one-time authentication ticket into the launch URI, and transactionally swaps the `.ROBLOSECURITY` cookie in the client's own store - under a file lock, backed up, and **only committed after the client successfully starts**. Any failure restores your previous session. Nothing is injected and no client files are modified beyond that data file.

Because each launch selects its account explicitly, launching from the website uses the account logged in on the website.

## Managing accounts

- **Update token** - a saved session can expire (logout-everywhere, inactivity). Re-authenticate in place without losing the account's data.
- **Remove** - forgets the account locally; never signs you out anywhere.

## Roblox's built-in account picker

The official client account picker also works alongside Onyxstrap. If you log into a different account directly in the client, that session stays yours - Onyxstrap only changes it when you explicitly launch as a saved account.
