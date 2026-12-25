# mabu-bots

[English](README.md) | [日本語](README.ja.md)

An organization for **Discord bots** developed personally by Mabu.
We build bots for community management, image generation, server automation, and utilities.

- 👤 Developer: [@i-mabu](https://github.com/i-mabu)
- 🌐 Web services organization: [@mabu-works](https://github.com/mabu-works)
- 💬 Community "Mabu Saba": [discord.gg/GKkW4wCAVp](https://discord.gg/GKkW4wCAVp)

## Bots

| Bot                                                                   | Description                                                                                                                |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [mabubot](https://github.com/mabu-bots/mabubot)                       | All-in-one bot for the Mabu Saba server (welcome, auto-roles, levels/XP, mini-games, moderation, polls/recruitment/timers) |
| [suzushiro](https://github.com/mabu-bots/suzushiro)                   | "Suzushiro" for the Minase group (fortune slips, daily content, 9 point-based mini-games)                                  |
| [invite-tracker-bot](https://github.com/mabu-bots/invite-tracker-bot) | Invite link generation, usage tracking, and join/leave notifications                                                       |
| [logbot](https://github.com/mabu-bots/logbot)                         | Server log collection (per-type notification destinations, voice-channel time tracking)                                    |
| [makeitaquote-bot](https://github.com/mabu-bots/makeitaquote-bot)     | Turns messages into quote-style images (Make It a Quote format)                                                            |
| [fake-tweet-bot](https://github.com/mabu-bots/fake-tweet-bot)         | Creates tweet-style images (Fake Tweet format)                                                                             |
| [forgebot](https://github.com/mabu-bots/forgebot)                     | Extensible bot "FORGE" for building your own commands and automations                                                      |
| [reishou-bot](https://github.com/mabu-bots/reishou-bot)               | Self-checks how "sarcastic" your own messages sound                                                                        |
| [server-guard](https://github.com/mabu-bots/server-guard)             | Health-monitoring script for servers and bots                                                                              |

## Technical notes

- Main language: TypeScript (discord.js)
- The bots include connection monitoring (a READY watchdog) and restart automatically on anomalies
- Repositories are public, with some exceptions
