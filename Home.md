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
program QuickStart;

{$mode objfpc}{$H+}

uses
  {$IFDEF UNIX}
  cthreads,
  {$ENDIF}
  Classes, fptelegram, SysUtils, tgsendertypes;

const
  { You will receive a token when you create your bot using @BotFather.
    See the section: Creating a Telegram bot in Lazarus (Longpolling) (Guides & Tutorials)}
  BOT_TOKEN = '7429426125:AAEvL47QGHNKk9AHrUwrmpY7KGcFGBb3KA8';
  CHAT_ID = 120881704; // Replace it with the real recipient's chat_id

var
  Reply: String;
begin
  if TgBotSendMessage(BOT_TOKEN, CHAT_ID, 'Hello from fp-telegram!', Reply) then
    WriteLn('Message sent successfully')
  else
    WriteLn('Error sending message: ', Reply);
end.    
```
## Guides & Tutorials
- [Creating a Telegram bot in Lazarus (Longpolling)](https://github.com/Al-Muhandis/fp-telegram/wiki/How-to-step-by-step.-Creation-telegram-bot-in-Lazarus-(longpolling))
- [Creating a Telegram bot in Lazarus (Webhook)](https://github.com/Al-Muhandis/fp-telegram/wiki/How-to-step-by-step.-Creation-telegram-bot-in-Lazarus-(webhook))

## Networking & Security
- [Using OpenSSH tunnels instead of proxy or VPN](https://github.com/Al-Muhandis/fp-telegram/wiki/Using-OpenSSH-tunnels-instead-of-proxy-or-VPN)
- [External OpenSSL libs for Windows builds](https://github.com/Al-Muhandis/fp-telegram/wiki/External-OpenSSL-libs-for-Windows-builds)
