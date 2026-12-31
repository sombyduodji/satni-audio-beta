# Sátni FST sound packs for the BETA

Finnish, Norwegian and English sounds for the word lists and listening practice in the BETA of
[Sátni FST](https://github.com/sombyduodji/satni-fst). The app downloads a pack only when the user asks for it and keeps it
on the device. This repository is for testing: the packs will be replaced and may move. The released app doesn't use it.

- `fi-listat/`, `nb-listat/`, `en-listat/`: one pack per language.
- `*.bin`: Ogg Opus clips one after another, at most 3 MB per file. The name has the first 10 hex digits of the file's SHA-256. A name
  that starts with `x` is a file of later additions or corrections.
- `index.json`: `files` = `[name, bytes, first clip, number of clips]`; `clips` = `[id, version, bytes]` in file order, where
  `version` is the first 6 hex digits of the clip's MD5; `words` = `text: [clip number, seconds, rank]`.

## Voices

Every clip is synthetic speech, made offline.

- **Finnish:** [Chatterbox Finnish](https://huggingface.co/Finnish-NLP/Chatterbox-Finnish) (Finnish-NLP, MIT; fine-tuned
  from Resemble AI's Chatterbox, MIT). The voice is modelled on a
  [LibriVox recording](https://archive.org/details/salmelan_heinatalkoot_1509_librivox) read by Harri Tapani Ylilammi
  (public domain). The audio carries Resemble AI's inaudible Perth watermark. Some names of birds, animals, plants and fish,
  and some words for vehicles, buildings, books and instruments, are made with
  [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) (OpenBMB, Apache 2.0) in the same reader's voice, without that watermark.
- **Norwegian:** [Piper](https://github.com/rhasspy/piper) voice `no_NO-talesyntese-medium` (rhasspy/piper-voices, MIT;
  trained on Språkbanken's talesyntese data, CC0).
- **English:** Resemble AI's [Chatterbox](https://github.com/resemble-ai/chatterbox) (MIT), its built-in default voice.
  Some names of birds, animals, plants and fish are made with [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) (OpenBMB,
  Apache 2.0) in a voice modelled on David Clarke's
  [LibriVox recording](https://librivox.org/the-adventures-of-sherlock-holmes-version-4-by-sir-arthur-conan-doyle/) (public domain).

## Texts

The texts are the Finnish, Norwegian and English sides of the app's word lists. The sources of the lists and of the verb
forms are in the app's [CREDITS](https://github.com/sombyduodji/satni-fst/blob/main/CREDITS.md); the Norwegian verb forms come
from [Norsk ordbank – bokmål 2005](https://www.nb.no/sprakbanken/ressurskatalog/oai-nb-no-sbr-5/) (CC BY).

## Licence

The clips are licensed under [CC BY 4.0](LICENSE). Attribution: Sátni FST word audio, with the voices above.
