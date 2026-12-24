# Claude usage meter

A small floating widget for Mac that shows how much of your Claude plan you have used: your current 5-hour session, your week, and when each one resets.

![The two designs, each in normal view and as a small tile](images/design-options.png)

This is an unofficial project. It is not made or supported by Anthropic.

## What it does

- Shows your session and weekly limits as percentages, with a countdown to each reset.
- Marks how much of the time has passed, so you can see if you are using your limit faster than the clock.
- Turns orange at 70% and red (coral in the poster design) at 90%.
- Switches between a normal view and a small tile, in light or dark mode.
- Stays on top of other windows, and hides or shows with **Option + Shift + U**.
- Puts your session percentage in the menu bar.

It updates every 5 minutes by running Claude Code's own `/usage` command, which uses no tokens.

## What you need

- A Mac with the latest [Claude desktop app](https://claude.com/download).
- A paid Claude plan (Pro, Max, Ultra, Team or Enterprise). Claude Code is not part of the free plan.
- [Claude Code](https://code.claude.com/docs/en/setup), signed in with that same account.

## Set it up

**1. Install Claude Code and sign in.** Skip this if you already use it. Open Terminal and paste:

```bash
curl -fsSL https://claude.ai/install.sh | bash
~/.local/bin/claude auth login
```

**2. Check that it can see your limits:**

```bash
~/.local/bin/claude -p "/usage"
```

You should see lines like `Current session: 23% used`. If you installed Claude Code another way, use `claude` in place of `~/.local/bin/claude`.

**3. Download one design** from the [`widget`](widget) folder: `usage-meter-crayon.html` or `usage-meter-poster.html`.

**4. Give it to Claude.** In the Claude desktop app, start a new chat, attach the file, and send:

> Publish the attached HTML file as an artifact, exactly as it is. Title it "Usage meter" and declare the desktop capability, so that I can install it as an app. Read the code first and tell me what it runs on my Mac.

**5. Install it.** Open the artifact in the desktop app and press **Install as app**. The same option is in the artifact's title menu.

**6. Open Usage meter from your apps**, press **Set up**, and allow the permissions.

To open it when your Mac starts, add it in System Settings > General > Login Items.

### Why you need your own copy

The widget asks for "full access", because that is the only way an artifact app can run Claude Code. Claude usually refuses that permission for an artifact owned by someone outside your organisation, so a link to somebody else's copy will not work.

## What it runs on your Mac

Full access is a broad permission, so read the code before you allow it. The widget:

- looks for the `claude` program in the usual places
- runs `claude -p /usage`, and `claude auth status` when a limit is missing or you open the account report
- keeps its settings and recent weekly percentages in its own local storage

It does not read your password or login token, and it does not send your usage anywhere. It loads its fonts from Google Fonts.

## Make it your own

See [DESIGN.md](DESIGN.md) for the design options, the trade-offs, and prompts you can give Claude to restyle it.

## If something goes wrong

| What you see | What to do |
|---|---|
| "Claude Code is not on this Mac yet" | Do step 1, then press **Try again** |
| "Claude Code is not signed in" | Run `claude auth login` and use the account that has your plan |
| No session figure | Right-click the widget and choose **Account and raw report**. Verified Ultra accounts have no 5-hour limit, so none is shown |
| No **Install as app** option | Update the Claude desktop app. On a Team or Enterprise plan, ask an owner if it is turned on |
| The old icon is still in the Dock | Quit and reopen, or remove it from the Dock and drag it back in |
| The shortcut does nothing | Another app may use it. Right-click the widget and choose **Shortcut to show or hide** |

The widget reads the text that `/usage` prints. If a Claude Code update changes that wording, the `parse` function in the HTML file is the part to fix.

Tested with Claude Code 2.1.358.

## Licence

MIT. See [LICENSE](LICENSE).
