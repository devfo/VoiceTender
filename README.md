<img src="images/logo.png" width="96" alt="Logo of VoiceTender: a V made of white and blue sound bars">

# VoiceTender

VoiceTender is a small Windows app that changes your voice before it reaches your games and voice chats. It makes your voice harder to match with other recordings of you, and it runs only on your PC.

**Not available for download yet** · for 64-bit Windows 10 and Windows 11 · free

<br>

> [!NOTE]
> **VoiceTender is still being tested.** It has only been used on one PC so far. The download will come to this page when it is ready.

> [!WARNING]
> **Use at your own risk.** Your voice becomes harder to match, but you are not anonymous. No one can promise that every game or anti-cheat allows voice changers, so check the rules first. You alone decide to use it, and you carry the risk.

![The Voice page of VoiceTender while the changed voice is going out, with the choice of voice, extra hiding and speed](images/voice.png)

![The Apps page of VoiceTender, with a choice between changed voice and real voice for each program](images/apps.png)

*The pictures were made on a slow test computer, so "Model busy" is higher there than usual.*

## What it does

When you talk, the app turns your voice into another one and sends it to a virtual microphone. In each game or program you pick that microphone once, and it hears the changed voice.

- **Choose per program:** for example the changed voice in your games and your real voice in TeamSpeak, or the other way round.
- **Two voices, three speeds:** listen to yourself live, or record 8 seconds and compare every version.
- **Extra hiding:** learns your voice once, in 40 seconds, and makes it harder to match. It is on from the start.
- **One bar that tells you what goes out:** it turns orange when it sees a program using your normal microphone although you chose the changed voice.
- **Silent when in doubt:** the app starts silent. If something fails, it stops sending and never switches to your real voice.
- **Keyboard noise:** sounds that are not speech are muted, such as typing while you say nothing.
- **A key to go silent:** works while a game is open.

## How well it hides your voice

It helps, but it does not make you anonymous. We tested it against a program that compares voices. The attacker had about 30 seconds of the real voice, used the same voice changer, and had to find the right person among 15 people.

| | Right person found |
| --- | --- |
| Without extra hiding | 87% |
| With extra hiding | about half the time |

Your accent, the words you use and your user name can still give you away. Only saying nothing is fully safe.

## What to expect

- **Delay:** others hear you about 0.3 to 0.4 seconds later.
- **Clarity:** some words get less clear, more so with a strong accent.
- **Language:** it works best in English. Other languages work too, but can get an English accent and be harder to understand.
- **Processor:** the app runs on your processor, not on your graphics card. On our test PC, with a fast gaming processor, it was busy about 10% of the time. We have not measured the effect on FPS yet.

## How you will set it up

1. Unpack the download into its own folder.
2. Open `VoiceTender.exe`. There is no installation.
3. Read the text on the screen aloud for 40 seconds, as loud as you talk in a game.
4. Try "Hear myself". This works without anything else.
5. To send your voice to games and programs, install the free virtual microphone [VB-CABLE](https://vb-audio.com/Cable/). Check the rules of your game first.
6. Look at Windows' sound settings. Your headphones must be the output and your real microphone the input, because installing VB-CABLE can change both.
7. In each program that should get the changed voice, pick "CABLE Output" as the microphone.
8. Click "Send to apps", and test it with a friend before you play.

The app must be running and sending. While it is closed or silent, programs set to "CABLE Output" hear nothing.

**Steam:** it has one microphone setting for all games that use Steam voice, such as Counter-Strike 2. Programs with their own voice chat have their own setting, so pick "CABLE Output" there too.

**Remove it:** use "Delete the app" in Settings. It deletes your settings and your calibration, then shows you the program file, so you can delete that too. VB-CABLE is removed separately in Windows.

## Privacy

- The current version never goes online. It has no account, no ads and no tracking.
- Your recordings are never saved. Your settings, your calibration and a log without sound stay on your PC.
- The calibration file describes your real voice. Keep it private and don't send it to anyone.
- The app only looks at which programs use a microphone or play into the virtual one. It never touches a game or its files.

## Feedback

[Ask a question or suggest a feature](../../issues). Please don't attach recordings of your voice.

## Licenses

The voice model is [MeanVC2](https://huggingface.co/moonbox-dev/MeanVC2-ONNX) (Apache License 2.0). Voice 2 and extra hiding are made from the Piper voice "ryan" (CC BY-NC-SA, not for sale). The full list is in the app under "About".

---

VoiceTender is not made or endorsed by Valve, Discord, TeamSpeak or VB-Audio.

© 2027 devfo
