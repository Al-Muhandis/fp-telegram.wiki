# fp-telegram

**fp-telegram** is a framework for creating Telegram bots using FreePascal/Lazarus. It provides a convenient API for working with the Telegram Bot API, allowing developers to create bots quickly and efficiently.

## Features
- Sending and receiving messages
- Handling commands and inline buttons
- Working with attachments (photos, videos, files)
- Support for both webhook and long polling
- Easy integration with other modules

## Installation

[How to step by step. Creation telegram bot in Lazarus (longpolling)](https://github.com/Al-Muhandis/fp-telegram/wiki/How-to-step-by-step.-Creation-telegram-bot-in-Lazarus-(longpolling))

[How-to step-by-step. Creation telegram bot in Lazarus (webhook)](https://github.com/Al-Muhandis/fp-telegram/wiki/How-to-step-by-step.-Creation-telegram-bot-in-Lazarus-(webhook))

See the [Installation Guide](https://github.com/Al-Muhandis/fp-telegram/wiki/Installation).


## Quick Start
A simple bot example:

```pascal
uses
  fptelegram;

var
  Bot: TTelegramBot;

begin
  Bot := TTelegramBot.Create('YOUR_BOT_TOKEN');
  Bot.Run;
end.
```
## Guides & Tutorials
- [Creating a Telegram bot in Lazarus (Longpolling)](https://github.com/Al-Muhandis/fp-telegram/wiki/How-to-step-by-step.-Creation-telegram-bot-in-Lazarus-(longpolling))
- [Creating a Telegram bot in Lazarus (Webhook)](https://github.com/Al-Muhandis/fp-telegram/wiki/How-to-step-by-step.-Creation-telegram-bot-in-Lazarus-(webhook))

## Networking & Security
- [Using OpenSSH tunnels instead of proxy or VPN](https://github.com/Al-Muhandis/fp-telegram/wiki/Using-OpenSSH-tunnels-instead-of-proxy-or-VPN)
- [External OpenSSL libs for Windows builds](https://github.com/Al-Muhandis/fp-telegram/wiki/External-OpenSSL-libs-for-Windows-builds)
