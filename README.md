# Landline

Chat with everyone on your local network, without a server, an account or the internet. Computers talk to each other directly.

**[Download Landline 1.1.0](https://github.com/v0xl7/landline-releases/raw/main/Landline-1.1.0.exe)** for 64-bit Windows 10 and 11. It is one file, and nothing gets installed.

![A private chat in Landline](docs/light.png)

## What it does

- One chat for **everyone** on the network, **private chats** between two people, and **groups**
- **Voice calls** between two people
- **Files and pictures** up to 100 MB: attach them, drop them in, or paste a screenshot
- Replies, reactions, editing, deleting, and messages that disappear after a time you choose
- Messages for people who are offline wait, and arrive when you are both online
- A password that locks all your chats, with backups and a recovery file
- Search, notifications, light and dark look, six colours
- In **English and Italian**

## Get started

1. Put `Landline-1.1.0.exe` in a folder of its own, on your computer or a USB stick, and open it.
2. If Windows warns about an unknown program, choose **More info**, then **Run anyway**. The program has no paid certificate.
3. If the Windows firewall asks, allow Landline on **private networks**, so that others can find you.
4. Choose your language, then a name and a password. Landline then offers to make a **recovery file**, in case you forget the password.

5. Closing the window takes you offline, and messages only arrive while you and the sender are both online. To keep receiving them, minimise the window, or turn on *Settings > Stay online in the notification area*.

Everyone who opens Landline on the same network appears by itself. If someone is missing, open *Settings > Connect by address* and type the address shown in their Settings. Guest Wi-Fi often keeps computers apart.

| Login | Dark look |
|---|---|
| ![Login screen](docs/login.png) | ![Dark look](docs/dark.png) |

## Your chats

Your chats are encrypted, in the folder `Landline Data` next to the program. Keep the two together. To give Landline to someone else, send only the `.exe`, never that folder.

- **Lock:** closing the window locks your chats and takes you offline. So does Ctrl+L. Minimise the window to stay online. Landline also locks when Windows is locked, and after 15 minutes without mouse or keyboard. You can change both in Settings.
- **Backup:** *Settings > Save a backup* makes one locked file. Keep it on another drive. If the folder is lost, only a backup brings your chats back.
- **Forgotten password:** choose *Forgot your password?* and your recovery file. It only works together with your `Landline Data` folder, or a backup made after it. Keep it somewhere else, because whoever has both can open your chats. Without a recovery file, nobody can recover the password.

## Who is who

Anyone on the network can open Landline and pick any name. They cannot get into your existing chats, because each person has a key of their own, but they can start a new chat under a name you know.

Landline warns you when two people have the same name. To be sure about someone, open the details of your chat, compare the code with the one in their Settings, in person or on a call, and press **The codes match**. Landline remembers it, and drops the mark if they change their name. Letters that only look alike are not detected.

## Privacy

- Messages, files and calls go straight from computer to computer, encrypted, and never leave your local network.
- The internet is only used to look for a new version on this page. GitHub sees your internet address, and nothing about you or your chats.
- Message texts, files and names are stored encrypted. Times and network addresses are not.

## Updates

When there is a new version, Landline tells you after you log in. **Update now** installs it and restarts. **Update later** installs it the next time you open Landline. It only accepts versions signed by the author.

The new file is named after its version, so you may have to make a shortcut again, and Windows may ask about the firewall again.

**Coming from a test version (2.0 to 2.5.1)?** Those do not update by themselves, because the number is lower. Close Landline, put `Landline-1.1.0.exe` next to your `Landline Data` folder, open it, and delete the old `.exe`. Your chats stay.

## Good to know

- Landline runs on Windows only, in English or Italian.
- With no server, a message only travels while you and the other person are online at the same time. In a group, any member who has it can pass it on.
- Someone who joins for the first time does not see earlier messages.
- Use your `Landline Data` folder on one computer at a time.
