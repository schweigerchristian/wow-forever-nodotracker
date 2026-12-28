XP and gold tracker for **WoW Forever**, styled like Blizzard's built-in damage meter.

![NodoTracker](https://raw.githubusercontent.com/schweigerchristian/wow-forever-nodotracker/main/docs/screenshot.png)

## Features

- **This Session / Overall** via the yellow dropdown (Overall is kept until you reset it)
- Level progress with XP left and ETA
- Experience per hour, split into kills, quests and other (exploration)
- Gold per hour, net total, income and spending
- History graph (arrow at the bottom): experience and net gold per day plus gold balance for the last 14 days
- Settings in *Options → AddOns → NodoTracker* (font, sizes, width, scale, background)

## Commands

| Command | Action |
| --- | --- |
| `/ntr` | Show / hide the window |
| `/ntr reset` | Start a new session |
| `/ntr config` | Open the settings |
| `/ntr debug` | Show how each XP gain is classified |

## Notes

On WoW Forever, addons can't read the combat log. Kills are detected via the client's own (localized) XP chat message, quests via the quest turn-in event – so it works in every client language.

What changed in each version is in the file changelog.

## Feedback

Found a bug or have an idea? Leave a comment on this page or open an issue on [GitHub](https://github.com/schweigerchristian/wow-forever-nodotracker/issues), where you also find the source code.

## License

MIT © Nodormi
