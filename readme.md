# Live Phone Audio Transcriber (LPAT)
Live transcription from a phone over the local network, with the ability to detect tampering.
![LPAT graphic](assets/LPAT.gif)

``` Please do not run LPAT without informing everyone present as most jurisdictions require you to get consent for recording from all parties being recorded. ```

## Motivation
- Interviews may need transcripts, and cloud services require sending possibly sensitive audio to third parties.
- A transcript is at most as trustworthy as the original recording.

So LPAT keeps everything local and makes sure a session can be verified afterwards.

## Features
- No additional app on the recorder (phone, laptop, etc). Just any reasonably modern browser.
- Live transcript (large-v3-turbo) and a more accurate final pass (large-v3).
- Original audio kept without being modified.
- A hash chain over the received data and a signed manifest.
- Reasonable crash-safety through checkpoints.
- A lightweight ```verify``` command that only needs ```cryptohraphy```.
- Supports multiple clients at once.

## Trying out verification

![verification commands image](assets/verify-commands.png)

1. run ```python setup.py```
2. run ```python lpat.py verify example-sessions/$example$ --public-key example-sessions/public_key.pem```<br>(Replace `$example$` with a name from the table below)

||Example name|Changes?|Expected output|
|-|-|-|-|
|1|intact|None|INTACT|
|2|modified|transcript_final.jsonl edited|MODIFIED, with the edited file being pointed out.|
|3|modified-audio|audio.raw&transcript_final.jsonl edited|MODIFIED, with a hash chain mismatch warning along with it's position.|
|4|new-file|boo.txt added|MODIFIED, with the added file being pointed out.|
|5|removed-file|audio-converted.wav removed|MODIFIED, with the removed file being pointed out.|
|6|manifest-modified|manifest.json edited|MODIFIED, with a warning about signature not matching manifest.|
|7|manifest-removed|manifest.json removed|MISSING, with a warning the manifest missing.|
|8|signature-modified|manifest.sig edited|MODIFIED, with a warning about signature not matching manifest.|
|9|signature-removed|manifest.sig removed|MODIFIED, with a warning about signature missing.|

## Architecture
![LPAT diagram](assets/LPAT.svg)

The transcriber(s) live in their own process since them crashing could crash the server and stop a recording.

## Running the server (Windows)
Requirements: Windows, NVIDIA GPU with ~8 GB VRAM, ~5 GB disk, OpenSSL, Python 3.14
1. run ```python setup.py --full```
2. run ```python lpat.py```

3. A QR-code will pop up on your screen allowing you to open it on your phone.
4. A certificate warning will pop up, this is because HTTPS is using a self-signed certificate generated inside ```setup.py```. You may need to open a menu and press "proceed" etc to see the page.
5. You should see a fairly simple page with two buttons and a drop down for language.
6. Pressing start starts a session with the server, and you will start receiving a live transcript back from the server.
7. Pressing stop ends the session and the server will close the connection. You will find a session under sessions/ where there should be a transcript_final.jsonl, which was transcribed by the offline model.
8. You may wish to verify this session later on. ```python lpat.py verify sessions/<folder>```

## Limitations
- A valid signature only proves that the files haven't changed after signing. But it cannot prove that the server wasn't tampered with.
- LPAT cannot tell if an interview was staged.
- Transcripts are done by a machine learning model, so mistakes are possible.
- Audio is lost during a network drop, but it does get logged as a gap.

## Considerations & possible future improvements
- Anyone on the local network is able to start a session.
- Support for reconnecting to a session.

## [License](LICENSE)
