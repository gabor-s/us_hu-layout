# US layout extended with Hungarian characters for XKB

The [us_hu](us_hu) file adds Hungarian characters and the Euro sign to the US layout.

## The characters

| Key combination | Character |
| --------------- | :-------: |
| Right Alt + A   | á |
| Right Alt + E   | é |
| Right Alt + I   | í |
| Right Alt + O   | ó |
| Right Alt + P   | ö |
| Right Alt + [   | ő |
| Right Alt + U   | ú |
| Right Alt + Y   | ü |
| Right Alt + T   | ű |
| Right Alt + 5   | € |

### Caveat

While Caps Lock is on, Right Alt + Shift + [ still gives a capital Ő instead of a small ő. The other
accented letters work as expected.

## How to try

1. Copy the file [us_hu](us_hu) to `/usr/share/X11/xkb/symbols` folder.
2. Run the following command: `setxkbmap us_hu`

## How to make it persistent in OpenSUSE

1. Copy the file [us_hu](us_hu) to `/usr/share/X11/xkb/symbols` folder.
2. Modify the `/etc/vconsole.conf` and `/etc/X11/xorg.conf.d/00-keyboard.conf` files.

### Caveats

1. I couldn't make the new layout to show up in *YaST Keyboard*.
2. As soon as you execute *YaST Keyboard* (even if you click *Cancel*) the old layout (*English (US)* in my case)
will be used.

## How to make it persistent in Linux Mint Debian Edition (LMDE)

1. Copy the file [us_hu](us_hu) to the `/usr/share/X11/xkb/symbols` folder, readable by everyone. From the
root of this repository:

   ```sh
   sudo install -o root -g root -m 644 xkb/us_hu /usr/share/X11/xkb/symbols/us_hu
   ```

2. Modify the `/etc/default/keyboard` file and set `XKBLAYOUT` to `us_hu`. This is the system-wide default,
used for example by the login screen and the text console.
3. If you use Cinnamon, follow the steps below as well.

### Cinnamon

Cinnamon's own keyboard settings override `/etc/default/keyboard`, so the layout has to be selected
there as well. It only appears in the list after it is registered:

1. Back up `/usr/share/X11/xkb/rules/evdev.xml`, then add the following just before `</layoutList>`:

   ```xml
   <layout>
     <configItem>
       <name>us_hu</name>
       <shortDescription>hu</shortDescription>
       <description>English (US with Hungarian characters)</description>
       <countryList><iso3166Id>US</iso3166Id></countryList>
       <languageList><iso639Id>eng</iso639Id><iso639Id>hun</iso639Id></languageList>
     </configItem>
   </layout>
   ```

2. Log out and back in.
3. In *System Settings > Keyboard > Layouts* add *English (US with Hungarian characters)* and remove
the old layout.

In older Cinnamon versions it was enough to click on the `Reset to Defaults` button on the `Keyboard`
program's `Layout` tab. This button is no longer there in Cinnamon 6.6.4.

An update of the `xkb-data` package can overwrite `evdev.xml`. In that case add the entry again.

If the accented letters work but Right Alt + 5 doesn't give €, the similar *Hungarian (US)* layout is
probably active. Running `setxkbmap -query` should show `us_hu` as the layout.
