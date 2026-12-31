# Bulb control (Bluetooth)

Controls IKEA KAJPLATS bulbs over Bluetooth. No hub, no account, nothing to install.

There are two ways to use it:

- **Website:** open https://silvertmail-star.github.io/bulbs/ in Chrome or Edge on a Windows PC, or in Chrome on Android.
- **PC version:** double-click `start.bat` in this folder and keep the small black window open. It does the same, and
  it can also turn a phone into a remote. For a desktop icon, double-click `add-shortcut.bat` once and leave the
  folder where it is.

## Add a bulb

1. Turn the bulb off and on at the wall.
2. Stay within 1 to 2 metres of it.
3. Press **+**, type the 11-digit code from its sticker, press **Find bulb** and pick it in the browser's list.
4. Repeat for each bulb. Every bulb has its own code.

If a bulb was already added to a smart home app, turn it off and on 6 times first to reset it.

## How long a connection lasts

This uses the channel a Matter bulb opens for its first setup, and Matter limits that channel:

- A bulb listens for about 15 minutes after it gets power, some models for about 5.
- It ends every connection after 15 minutes. The page starts a fresh one just before the bulb stops listening, so
  one flip of the switch gives up to about 29 minutes. The light keeps the colour and brightness you chose.
- After that, flip the switch. If the page is still open, the bulb comes back by itself.
- If the connection breaks while the bulb still has power, the bulb can be found again after up to 40 seconds.

After reloading the page, each bulb has to be picked in the browser's list again. Names, codes and scenes are
remembered. Only one device can be connected to a bulb at a time.

## A phone as the remote, iPhones too

1. Start the PC version, connect the bulbs there, and press **Phone remote**.
2. If Windows asks about the firewall, choose Allow.
3. Scan the code with the phone's camera. The phone has to be on the same Wi-Fi as the PC.

The PC does the Bluetooth, so it has to stay awake, near the bulbs, with the page and the black window open. The phone
only sends commands. They stay inside your Wi-Fi, and the codes never leave the PC. To keep the remote at hand, add
the page to the phone's home screen. If the PC gets a new address from the router, scan the code again.

If the phone can't open the link, Windows may be blocking it: open Windows Security > Firewall & network protection >
Allow an app through firewall, and tick Windows PowerShell for both kinds of network.

## Why an iPhone can't do it alone

Apple blocks apps from writing to Matter devices over Bluetooth, so no browser on an iPhone or iPad can control the
bulbs directly, Bluefy included. The same goes for Macs. An Apple engineer confirms it here:
https://github.com/project-chip/connectedhomeip/issues/31135

Apple has a temporary developer profile that lifts the block, "Bluetooth Central Matter Client Developer Mode". It is
meant for app developers, it expires, and it is untested with this page:
https://github.com/project-chip/connectedhomeip/blob/master/docs/guides/darwin.md#profile-installation

## If it doesn't connect

Turn the bulb off and on and try again: the page then uses smaller packets by itself. If the bulb isn't in the list,
open "The bulb won't connect" in the Add bulb window and tick "Show every Bluetooth device". "Technical log" at the
bottom of the page shows what happened. It doesn't contain the codes.

The codes are saved only in the browser where they are typed. They are not in this folder or on the website. The
website and the PC version save separately, so bulbs have to be added in each.

## Credits

The Bluetooth and Matter engine is from https://github.com/Pronoob69/Claude-fixes. It includes noble-curves and
noble-hashes, MIT License, (c) 2022 Paul Miller. The font is Montserrat, SIL Open Font License.
Not affiliated with IKEA.
