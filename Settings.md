**Settings** is at the foot of the rail, connected or not. On the left are the topics with what is set now.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/settings-dark.png"><img alt="Settings with the three choices for the appearance" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/settings-light.png"></picture>

| Topic | What you set |
|---|---|
| **Connection** | simulator or controller, its address, **Search network**. Connecting never moves the machine and sends no unlock, reset or feed hold |
| **Machine profile** | which machine Kerf works for; new, copy, save or load as a file |
| **Plasma source** | plasma cutter with cartridges or nozzles, arc OK, marking with plasma |
| **Axes** | travel, speed, acceleration, jog speeds; by hand or from FluidNC's `config.yaml` |
| **THC** | whether there is one, its address and output. It connects together with the machine |
| **Probing** | the switch travel of the floating head, [ohmic sensing](#probing), a test |
| **Laser crosshair** | whether there is one, the offset to the torch, **Check offset** |
| **Appearance** | dark, light, or as the system |
| **Language** | Deutsch or English |
| **Interfaces** | the key for [Onshape](#interfaces). Not in the web demo |
| **AI support** | off until you switch it on; provider, key, model, limit. Not in the web demo |

Everything from machine profile to laser crosshair belongs to the machine in use, see [Machine profile](Machine-profile). While connected, most of it is locked.

## Probing

**Float switch travel** is how far the torch presses onto the sheet until the switch triggers. **Test probing** moves down to the contact and back up, and sets nothing.

**Ohmic sensing** uses the shield of the torch as a second contact. It is off as shipped and needs an ohmic ring and a second input on the controller (`toolsetter_pin` in `config.yaml`). If the shield finds no contact, on paint or rust for example, the height comes from the float switch. Jobs then run over the connection, not from the SD card. **It has never run on a machine yet.**

If the float switch sticks while ohmic sensing is on, the torch stands 1.5 mm too high.

## Interfaces

> [!NOTE]
> Newer than version 0.1.0-alpha.9. Until the next version it is only in the source code, not in the installer or the web demo.

For [parts from Onshape](Draw#from-onshape) Kerf needs a key from your Onshape account, once:

1. On cad.onshape.com open your account at the top right, then **My account** and **Developer**.
2. Create one under **API keys**. Permission to read documents is enough.
3. Paste both parts in Kerf. Onshape shows the secret one only once.

Kerf keeps both in the Windows credential store, not in a file, shows only the last 4 characters and sends them only to cad.onshape.com. It never writes anything to Onshape. The page also shows how many requests this device made this year, and **Pictures** can be switched off to save some.

**Remove** deletes the key from this device. It stays valid in Onshape until you delete it there.

## AI support

Draws proposals from your description, see [Describe the part](Draw#describe-the-part) and the [examples](AI-examples). It never moves the machine and has no access to it.

**Off** means off: nothing of it shows anywhere but this line, and nothing is sent to anyone.

1. **Switch on** and choose a provider: Anthropic, OpenAI, Google, xAI, another service with its own address, or your own computer (Ollama, for example, then without internet).
2. Paste the **key** (API key) from the provider's site and tap **Check**. Kerf keeps it in the Windows credential store, not in a file, and shows only its last characters. Requests are billed by the provider; a chat subscription usually does not cover them. Your own computer needs no key, only the address.
3. **Model:** Kerf starts with a strong one from the provider's list; another one can be chosen.
4. **Sample parts:** the model draws 20 descriptions, and Kerf compares them with what they should be. This tells you how far to trust it, and counts as 20 requests.
5. **At most:** how many requests a month this device may make. Kerf asks once it is reached. Set a limit in money at the provider.

What is sent: your description, your answers to questions, a photo if you add one, and for a change the proposal so far. Never your own sketch, other files or the machine profile. A photo is made smaller and written anew first, so the place and time a phone stores in it are not sent.

**Phone:** shows once a phone is paired, see [Describe the part](Draw#describe-the-part). **Unpair** makes its QR code and its page useless. Kerf serves the page only to devices in your own network, only with the key from the QR code, and only while the AI support is on. It takes pictures and words, nothing else, and has no way to the machine. The way through your Wi-Fi is not encrypted.

A stored key can be removed while the support is off, too. It stays valid at the provider until you delete it there.

## Appearance

**Dark** is for a dark workshop, **Light** for daylight. **As the system** follows Windows. Kerf starts dark until you choose. It changes at once, also while a job runs.

In both, a colour means the same: blue is what to do next, orange the torch, green ready, yellow something to look at, red a fault or Stop, violet the simulator, magenta the laser.
