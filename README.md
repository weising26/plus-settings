# Plus+ and GO Plus settings pages

Web pages that connect over Web Bluetooth to a Pokémon GO Plus emulator and
change its settings. Open them in **Chrome on Android**.

| Page | Device | Settings |
|---|---|---|
| [index.html](index.html) | nRF52 Plus+ emulator (XIAO nRF52840) | board name, auto-catch (off / all / only new), auto-spin, random delay, alert link, movement wake, Pokémon Sleep data, light sleep delay, pairing reset, status |
| [pgp.html](pgp.html) | pgpemu GO Plus emulator (XIAO ESP32-S3) | auto-catch, auto-spin, phones at once, LED, power bank ping, log level, secrets slot, button, restart, status |
| [search-builder.html](search-builder.html) | none | Pokémon GO search string builder: filters, Pokédex picker, sample strings |
| [max-particles.html](max-particles.html) | none | Max Particle planner: spots, walks and spends to land in a target range |
| [spelling.html](spelling.html) | FoloToy AI Passport (Spelling page) | type a spelling list, make each word's sound with a Piper voice in the browser, send list and sounds to the Passport |
| [gb-pad.html](gb-pad.html) | FoloToy AI Passport (Game Boy firmware) | passes a Bluetooth gamepad paired with the phone (read with Chrome's Gamepad API) on to the Passport's Game Boy; touch buttons too |

Each page needs firmware that includes its settings service. For the Plus+,
disconnect the device from Pokémon GO first. The GO Plus page can connect while
phones are playing, as long as the device is still advertising.

The spelling page takes English, Chinese or Malay. It downloads the voice for the
language (about 60 MB each, from the Piper voices on Hugging Face) the first time and
keeps it in the browser's cache. Chinese is read from pinyin (pinyin-pro) by the
xiao_ya voice, or by huayan; Malay is read by the Indonesian voice with Malay
pronunciation. Each line is also drawn as a picture, which the Passport shows when
the answer is revealed. The words are
turned into speech on the phone; they are not sent anywhere except the Passport.

This repository contains only the pages. It holds no device keys, flash images
or BLE addresses.
