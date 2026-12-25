# mabu-bots

[English](README.md) | [日本語](README.ja.md)

まぶが個人開発する **Discord Bot** の組織です。
コミュニティ運営、画像生成、サーバーの自動化やツール系 Bot を作っています。

- 👤 開発者: [@i-mabu](https://github.com/i-mabu)
- 🌐 Web サービスの組織: [@mabu-works](https://github.com/mabu-works)
- 💬 コミュニティ「まぶ鯖」: [discord.gg/GKkW4wCAVp](https://discord.gg/GKkW4wCAVp)

## Bot 一覧

| Bot                                                                   | 内容                                                                                            |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [mabubot](https://github.com/mabu-bots/mabubot)                       | まぶ鯖向け総合 Bot（歓迎・自動役職・レベル/XP・ミニゲーム・モデレーション・投票/募集/タイマー） |
| [suzushiro](https://github.com/mabu-bots/suzushiro)                   | 水無瀬組「すずしろ」（おみくじ・今日のコンテンツ・ポイント制ミニゲーム9種）                     |
| [invite-tracker-bot](https://github.com/mabu-bots/invite-tracker-bot) | 招待リンクの生成・使用記録・参加/退出通知                                                       |
| [logbot](https://github.com/mabu-bots/logbot)                         | サーバーのログ収集（種別ごとの通知先設定・VC通話時間計測）                                      |
| [makeitaquote-bot](https://github.com/mabu-bots/makeitaquote-bot)     | 発言を名言風画像にする Bot（Make It a Quote 形式）                                              |
| [fake-tweet-bot](https://github.com/mabu-bots/fake-tweet-bot)         | ツイート風画像を作る Bot（Fake Tweet 形式）                                                     |
| [forgebot](https://github.com/mabu-bots/forgebot)                     | 自分でコマンドと自動化を作れる拡張型 Bot「FORGE」                                               |
| [reishou-bot](https://github.com/mabu-bots/reishou-bot)               | 自分の発言の「冷笑っぽさ」をセルフチェックする Bot                                              |
| [server-guard](https://github.com/mabu-bots/server-guard)             | サーバーと Bot の死活監視スクリプト                                                             |

## 技術メモ

- 主な言語: TypeScript（discord.js）
- 全 Bot に接続監視（READY ウォッチドッグ）を搭載し、異常時は自動で再起動する構成
- リポジトリは一部を除き公開しています
