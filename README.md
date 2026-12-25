# Suflör

A Windows and macOS app that makes international business meetings easier for Turkish-speaking teams. Suflör is Turkish for prompter, the person who whispers lines to an actor on stage.

- **Follow:** shows live Turkish captions for what the other side says, with the speaker's name from Teams, or "Konuşmacı 1", "Konuşmacı 2" (Speaker 1, 2) told apart by voice.
- **Reply:** suggests short replies in English with their Turkish, and turns the Turkish you type into English you can read aloud.
- **Remember:** keeps a bilingual transcript, lets you star important moments and writes a summary.

Everything runs on the user's own computer; no audio or text from the meeting leaves it.

The interface is in Turkish. Button names are given below as they appear, with their meaning in brackets.

## Compatibility

| | |
|---|---|
| Windows | 10 or 11, 64-bit. Tested on Windows 11. Uses Python 3.14 (64-bit), which the setup installs if it is missing. |
| macOS (preview) | 14.2 or later, Apple Silicon or Intel. Tried only on virtual Macs with recorded speech: **recording the Mac's sound, the microphone and a Teams meeting have not been tried on a real Mac yet.** |
| Memory | About 3.4 GB RAM on the CPU |
| Graphics card | Optional. With an NVIDIA card, speech recognition (except Turkish), translation and suggestions run on it and use about 3 GB of its memory. Without one, or if the card fails, the app runs on the CPU. Nothing for the card is downloaded unless there is one that can be used (Maxwell or newer, driver for CUDA 12). |
| Speaker names | On Windows from the live caption panel of the Teams desktop app. Without it, and on macOS, speakers are told apart by voice and numbered. |
| Not supported | Linux; AMD, Intel and Apple graphics acceleration |

## Setup

### Windows

1. Download `Suflor.exe` from [Releases](https://github.com/lflonn/Suflor/releases/latest) and open it. The file is not signed, so Windows may show a warning: choose **More info > Run anyway**.
2. Choose a folder and press **Kur** (Install). It downloads about 3 GB and uses about 3 GB on the disk; 5 GB must be free. With an NVIDIA card it downloads about 0.7 GB more and uses about 4 GB. If it is interrupted, it continues where it stopped.

No administrator rights are needed. If there is no suitable Python, the setup installs it for your user account; it stays when you delete the app and can be removed under *Settings > Apps*. The app goes into the folder you chose, with a shortcut on the desktop and in the Start menu. To uninstall, delete the folder and the shortcuts.

To repair the installation, or after moving the folder, hold **Shift** while opening `Suflör.exe` and press **Onar** (Repair).

### macOS

1. Open Terminal and paste this line. It downloads Suflör for your kind of Mac into the folder `Suflor` in your home folder and starts the setup:

   ```bash
   cd ~ && curl -fLo Suflor.zip "https://github.com/lflonn/Suflor/releases/latest/download/Suflor-mac-$(uname -m).zip" && unzip -q Suflor.zip && rm Suflor.zip && bash Suflor/Suflor.command
   ```

   The setup downloads about 3 GB, including Python, and uses about 3 GB on the disk; 5 GB must be free. If it is interrupted, open `Suflor.command` again and it continues.
2. After **Başlat** (Start), macOS asks to let Terminal record system audio and use the microphone. Allow both. If you refused, change it under *System Settings > Privacy & Security* and open the app again. Without the permission macOS delivers silence instead of an error.

The setup puts a shortcut, `Suflor`, on the desktop; macOS may ask to let Terminal access the desktop folder. If you refuse, open `Suflor.command` in the folder `Suflor` instead. Its Terminal window stays open while the app is in use. The app is not signed: if you download the zip file with a browser instead, macOS blocks it.

To repair the installation or after moving the folder, type `bash ~/Suflor/Suflor.command onar` in Terminal. To uninstall, delete the folder and the shortcut.

Differences from Windows: names are never read from Teams, the pronunciation is not shown, everything runs on the CPU, and a Teams window in full screen covers the captions. The shortcuts are Command+Return (suggest) and Command+1, 2, 3 (pick a reply).

### Updates

The app looks for a new version on GitHub when it opens and every 6 hours while it is open. **Ayarlar > Güncelleme** (Settings > Update) decides what happens:

| Choice | Effect |
|---|---|
| **Bana sor** (Ask me, default) | Asks first. After **Güncelle** the app closes, is updated and opens again. It never asks while it is listening; the question waits for **Durdur**. **Ertele** (Postpone) puts the question off for a day, for 7 days at most. After that the app downloads the update by itself and installs it the next time it is opened. |
| **Otomatik kur** (Install automatically) | Downloads in the background and installs the next time the app is opened |

Checking cannot be turned off. **Şimdi denetle** (Check now) looks at once, also after the question was postponed.

Your settings, transcripts, terms, `hazir.py`, `cumleler.py` and `sozluk.py` are kept. An update is installed only if it carries the digital signature of Suflör and has not been changed since. On Windows, version 1.0.0 cannot update itself: open the new `Suflor.exe` and press **Onar**.

## Use

1. Open Suflör from the desktop shortcut, or `Suflör.exe` (on macOS `Suflor.command`) in its folder.
2. Press **Başlat** (Start). English speech is translated into Turkish; Turkish speech is written as it is.
3. Type Turkish in the box at the bottom, press **Enter** and read the English aloud. Shift+Enter starts a new line.
4. When the other side stops talking, three replies in English appear with their Turkish below. Click one (or press Ctrl+1, 2, 3) to see it in large type.

- On the CPU the first suggestion comes about 5-7 seconds after the speech ends; it is faster with an NVIDIA card. If the other side speaks again, the suggestions are prepared again for the new words.
- The English you picked or typed stays on screen for at least 15 seconds. Press **Yeni öneriler** (New suggestions) for what arrived meanwhile.
- If a reply needs a fact about you, its place is left as `___`.
- Common meeting questions (introductions, questions so far, screen sharing, a suitable time) have ready replies in `app\hazir.py`, which you can change.
- Click an earlier caption to see suggestions for it. You can scroll back through the last 100 captions.
- The switch **Otomatik öneri** (Automatic suggestions) turns automatic suggestions on and off. **Cevap öner** (Suggest reply, Ctrl+Space) always works.
- Each suggestion can be made shorter (**Kısalt**), politer (**Kibarlaştır**) or replaced (**Başka öner**), in the list and while you are reading it in large type.
- Ready phrases that buy time (F1-F6), such as **Biraz düşüneyim** (Let me think), open at once. Change them in `app\cumleler.py`.
- An approximate pronunciation in Turkish letters is shown below the large English if Windows' English (US) voice is installed.
- **Ayarlar > Performans > Altyazılar nasıl gelsin?** (Settings > Performance > How should captions arrive?) decides when a caption appears. **Performans** (Performance, default) writes it when the person pauses. **Anlık** (Instant) writes while the person is still speaking, in a dimmer colour, and corrects it when the sentence is over. Until then the text can change or be wrong. It uses more of the processor and the battery, and suggestions can come later.
- **Ayarlar > Altyazı > Yazı boyutu** (Settings > Captions > Font size) makes the captions and the large English bigger or smaller.
- **Küçült** (Shrink) leaves a small window with only the last caption and the suggestions.
- The four bars at the top left are green while listening, turn amber and move while speech is heard, and turn coral when there is a problem.

### Terms

Open **Ayarlar > Altyazı > Terimler > Düzenle** (Settings > Captions > Terms > Edit) to add names and terms that should be heard and translated correctly. They are stored in `terimler.txt`, one per line.

| Written as | Effect |
|---|---|
| `Jane Smith`, `FortiGate` | Helps it to be heard correctly |
| `switch` | Heard correctly and kept as it is in the translation |
| `firewall = güvenlik duvarı` | Your equivalent is used in the translation |

About 320 network and network security terms are built in (`terimler-ag-guvenligi.txt`). The same window lists them under **Ağ güvenliği**, next to your own terms (**Sizin**), with a search box. To change a built-in translation, select the term, correct it and press **Ekle**. Your first 40 terms are used as a hint for recognition. For general words that are translated wrongly, use `app\sozluk.py`.

### Transcript and summary

- Speech is written to text files in the `transkriptler` folder with the time, the speaker, the Turkish and the original English. **Ayarlar > Transkript > Kayıtlı toplantılar** (Settings > Transcript > Saved meetings) opens them in the app.
- Your own words are recognised from the microphone and written as **Ben** (Me). The microphone opens with **Başlat** and closes with **Durdur** (Stop). **Muting yourself in Teams does not stop it.** Both can be turned off under **Ayarlar > Transkript**.
- **★ Önemli** (Important, F8) stars the last caption or the clicked one.
- **Özetle** (Summarise) writes a summary after **Durdur**. Check it against the transcript: the small local model can skip or misunderstand things. Starred sentences are copied into the summary unchanged.
- A headset is recommended. With speakers, the other side's voice is filtered out of the microphone, but your words can be incomplete when both sides talk at once.
- Tell the people in the meeting that you keep a transcript; workplace rules may require consent.

### Speaker names

Turn on live captions in the Teams meeting (**More > Captions**). The app reads the name from that panel, so it must stay visible inside the meeting window.

If Teams gives no name, or the sound comes from somewhere else, the app tells people apart by their voice and writes **Konuşmacı 1**, **Konuşmacı 2** and so on, in order of appearance.

- While the Teams panel is open, a caption waits up to 6 seconds for the Teams name before it gets a number.
- Once Teams has named a voice twice, that name is also used for the captions Teams misses.
- Very short words such as "Okay." from a voice not heard before stay without a name.
- Similar voices can be mixed up, and if two people speak without a pause between them, both end up in one caption with one name.
- The numbers start again from 1 if **Başlat** is pressed more than 30 minutes after **Durdur**, or when the app is reopened.

### Troubleshooting

- **No captions:** check *Settings > Devices > Speaker* in Teams and pick the same device from the audio output list in the app.
- **Wrong language detected:** open the language menu at the top left, which shows what is heard, and pick **İngilizce** (English) or **Türkçe** (Turkish).
- **To switch between the graphics card and the CPU:** pick **Ekran kartı** or **İşlemci** under **Ayarlar > Performans** (Settings > Performance). It takes a few seconds, captions continue meanwhile, and the choice is remembered. Suggestions are slower on the CPU. The environment variable `SUFLOR_ISLEMCI=1` forces the CPU.
- **The graphics card cannot be picked:** the same tab says why. After adding a card, press **Etkinleştir** (Activate) there; it downloads about 0.65 GB while captions go on. After installing the NVIDIA driver, press **Yeniden denetle** (Check again). If a card is missing only for a while, the app uses it again when it is back.
- **To reset the settings:** delete `ayarlar.json`.

## Limits

- It hears every sound the computer plays, not only Teams.
- Continuous speech is split at the latest every 8 seconds. With **Performans** its caption appears only then; with **Anlık** the words appear earlier.
- Accents, noise and overlapping speech cause more errors. Languages other than English and Turkish are translated through English and are weaker.
- Suggestions come from a small local model and can be wrong or out of place. Read the Turkish before you say them.

## Privacy

If the transcript is on, the text of the conversation and the speakers' names are written unencrypted to the `transkriptler` folder on this computer. Audio is never recorded. The voiceprints used to tell speakers apart stay in memory and are never written to disk. Suggestions and typed text stay in memory. On Windows, if other accounts of the computer could open the app's folder, the setup limits it to you and the administrators; on a Mac only you can open it. The internet is used only for setup and updates. The setup downloads everything from the releases of this repository; only computers with an NVIDIA card also get NVIDIA's libraries, from NVIDIA's packages on PyPI. The update check reads the list of versions from GitHub and sends nothing about you or your conversations; it cannot be turned off. Without an internet connection the app works as usual. The app does not sign in to Teams or press any button in it; it only reads the caption panel on the screen.

## License

Free to install and use, but not open source: it may not be copied, changed or passed on, see [LICENSE](LICENSE). This repository holds only the finished app under [Releases](https://github.com/lflonn/Suflor/releases), not its source code. The downloaded models and libraries keep their own licenses, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
