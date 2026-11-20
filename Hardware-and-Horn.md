# Hardware and the Horn

![The Hardware window with the controller profile, transport, ports and live raw log.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/hardware.png)


Connect a scoreboard controller, read its data, and choose the sound ScorePlus makes when a clock expires.

### Connect a controller

Press **Hardware** in the top row. Choose the controller, choose how ScorePlus should receive it, then press **Connect**. The connection is read-only: the controller remains the scorekeeper, and ScorePlus follows it. Turn on **Connect automatically** to restore the same connection when the app starts.

**Daktronics All Sport 5000** is decoded natively. Use a USB-serial adapter and a null-modem cable into the console's 25-pin RTD output; the port is **19200, 8 data bits, no parity, 1 stop bit, no flow control**. ScorePlus reads the RTD frame stream and keeps the console's field buffer, including score, clock, period, timeouts, possession, down and distance, play/shot clock and the baseball count. Every clock the console can start or stop — game, shot and play — is tracked from its own readings, so a START or STOP on the console moves the software clock with it. Press **STOP** on the console once after connecting, because the All Sport sends changes rather than dumping its full state on connection.

**No controller available?** Choose **Simulator — no hardware** and press **Connect**. It generates a live test feed — score, clock, period, possession, down and distance, shot clock and baseball count — so you can verify the Hardware window, the console updates and the audience output before connecting a real console. It is a test source, not a controller decoder.

The other controllers are supported through the paths their manufacturers actually publish:

| Controller | Native capture | Recommended live path | Notes |
| --- | --- | --- | --- |
| **All American 8000 / 9000** | 9000 has a DB9 **RS232 I/O**; the 8000's controller output is not publicly documented | Sportzcast ScoreLink → MQTT JSON | Native bytes are proprietary. Raw serial capture is available for diagnostics. |
| **OES ISC 9000** | **115200 8-N-1** on the Pro network option (often through a Digi serial-to-Ethernet adapter) | Sportzcast ScoreLink → MQTT JSON | OES' own field layout is proprietary and may need OES firmware/configuration. |
| **OES ISC Edge** | GAME OUT port exists | Sportzcast ScoreLink → MQTT JSON | No public ISC Edge data-output format was found. |
| **Scorebird NeST** | RS-232 or USB into the NeST | Scorebird WebSocket JSON | Ask `support@scorebird.com` for API/overlay access; the schema is not public. |
| **Sportzcast Scorebot** | The ScoreLink/ScoreConnect decodes the controller | Sportzcast MQTT JSON | Cloud: `score.sportzcast.net:8883` with TLS. Local: port `1883` without TLS. Topic example `bot/50/json`. Username is your Sportzcast email and password is your access token. |
| **Electro-Mech** | 1/4-inch stereo data jack (often D1/D2) | Sportzcast ScoreLink → MQTT JSON | The stereo data signal is not RS-232. Use the matching Sportzcast adapter. |
| **Fair-Play MP-70 / MP-80** | RS-232 through an FTDI adapter and null-modem cable | Sportzcast ScoreLink → MQTT JSON | Fair-Play names its native formats MP-69 and MP-70 but does not publish their byte layout. |

For a controller whose native format is not published, **Raw serial capture** logs the bytes with timestamps and never changes the game. It is a diagnostic mode for reverse engineering, not a substitute for a supported decoder. Reference material: [Sportzcast integration docs](https://docs.sportzcast.net/), the [Daktronics All Sport 5000 manual ED-11976](https://www.daktronics.com/web-documents/customer-service-manuals/ed11976.pdf), the [OES serial/network note](https://www.daktronics.com/en-us/support/kb/000015906), [Scorebird support](https://www.scorebird.com/support/user-manual/manual-13-faq), [All American support](https://allamericanscoreboards.com/technical-support/), [Electro-Mech consoles](https://www.electro-mech.com/control-consoles/), and [Fair-Play MP-80](https://www.fair-play.com/product/mp-80-control/).

### The horn

The **HORN** button sits beside the quick-layout controls. **Buzzer** is the first choice and the default; choose **Air horn** or **Siren**, or choose **Custom…** and pick a WAV, MP3 or AIFF file with the **…** button. The buzzer holds for four seconds; a second press replaces the sound that is playing, and the built-in sounds stop on their own.

The horn plays through Windows' default playback device. Set that device in Windows before the show if the horn needs to follow the program feed. The built-in **Air horn**, **Buzzer** and **Siren** use Mixkit recordings under the [Mixkit License](https://mixkit.co/license/#sfxFree); see [third-party notices](https://github.com/lhultimate/ScorePlus/blob/main/docs/third-party-notices.md).

Preferences → **Clock horns** can sound the selected horn automatically when the game clock reaches zero or when the play clock reaches zero. Both options are off by default.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
