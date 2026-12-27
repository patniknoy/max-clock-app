# Max Clock

**Total customization in your hands: make it whatever you wish, and turn your phone into a clock.**

> **Warning:** this app is bloated with customization. You have been warned.

Max Clock is a full-screen Android clock that shows the time with the largest digits that fit the display. Use it as a desk clock, or give an old phone a new life as a permanent digital clock.

<p align="center">
  <img src="docs/screenshots/landscape-seconds.jpg" width="100%" alt="Clock in landscape with seconds, small milliseconds, date and battery">
</p>
<p align="center">
  <img src="docs/screenshots/portrait.jpg" width="22.5%" alt="Clock in portrait with hours, minutes and seconds stacked">
  <img src="docs/screenshots/settings-portrait.jpg" width="22.5%" alt="Settings below the clock in portrait">
  <img src="docs/screenshots/landscape-pair.webp" width="53%" alt="Clock in landscape with small seconds, above the settings beside the clock">
</p>

- **Yours:** change every color, font, size and position directly on the clock, and see it change live.
- **Random looks:** swipe for new fonts and colors, get a new look every day, or save your own.
- **New color every day:** let the clock, date and battery change color by themselves at midnight.
- **Digital, bold, thin or outline digits** that fade, slide, flip, zoom or bounce when the time changes.
- **Night mode and quiet hours:** a dim red clock and no chimes while you sleep.
- **Easy to undo:** tap the text of any setting to set it back to default.
- **Big:** digits always grow to the largest size that fits, in portrait and landscape.
- **A real phone clock:** the screen stays on, chimes tell the time, and it can open by itself after a reboot.
- **Private:** no tracking, no permissions, no Google services, no ads. No internet needed, and nothing hidden in the background.
- **Small:** about 95 KB. Works on Android 5.0 and newer.

## Gestures

| Do this | To |
|---|---|
| Press and hold the clock, date, battery or an empty area | Open its settings |
| Pinch the clock, date, battery or corner digits | Resize that part |
| Swipe up or down | Make the whole display brighter or dimmer |
| Swipe left | Get a random look |
| Swipe right | Go back to the look before |
| Tap the clock | Show the rotate button for 10 seconds, or close the settings |
| Swipe left or right on the settings | Go to the next or previous tab. The page follows your finger. |
| Tap the text of a setting, such as "Size %" | Set it back to default |
| Tap a choice in a list | Try it. The list stays open, so you can try several in a row. |
| Double-tap or hold a choice | Choose it and close the list |
| Tap outside a list | Close it |

Changes apply at once and are saved automatically. Every switch says whether it is active. Settings that have no effect at the moment are gray, and a gray switch says why.

## Features

### Themes

- **Random look:** swipe left on the clock and the clock, date and battery each get their own random font, color, and bold or thin style. The clock is sometimes outlined. No part gets the same font twice in a row. Swipe right to go back.
- **My theme:** save a look you like and get it back at any time.
- **Classic White:** the default look.
- **Custom:** your own unsaved look. It stays in the list while you try other looks.
- **New theme every day:** a random look at midnight, always with another font than yesterday. If you saved My theme, it comes now and then too, with its own colors and font. The theme sets the colors, fonts, bold and outline, so those settings are gray and only show what it chose. Brightness stays as you set it. Turn it off to keep the look of today, or off and on for another random look. Your own earlier look stays in the list: choose Classic White and then Custom.

### Clock

- Hours and minutes on one line in landscape, or stacked in portrait, whichever gives bigger digits.
- 12-hour time with or without a zero in front (09:05 or 9:05), 24-hour time, or the same as the phone.
- **Ticking colon** that blinks every second while seconds are off.
- **Seconds** with the clock, or **small seconds** in a corner: top left, bottom left or bottom right. They change in the same way as the big digits.
- **Milliseconds** with the clock or in a corner.
- **Digit height:** stretch the digits to fill the height, with or without seconds.
- **Outline digits** with adjustable thickness. They light far fewer pixels than filled digits.
- **Digit change:** fade, slide, flip (like a flip clock), zoom, bounce, or at once.
- **Colon size** from 30% to 150%. A smaller colon leaves room for bigger digits.
- Color, font and size.

### Date

- Day and date together, above or below the clock.
- Your own date format (see [Date format](#date-format)).
- One size for both, or separate sizes for the day name and the date.
- Day and month names in Indonesian, English or the phone's language.
- Color, font and size.

### Battery

- Battery level at the top right, with a lightning icon while charging.
- Color, font and size, down to very small.

### Screen

- Stays on while the clock is open.
- Brightness for this app only. Set it to 0 to follow the phone again.
- **Night mode:** dims the clock between hours you choose, and turns it red if you like. When you change it, the clock shows the night look for a few seconds.
- Rotation: portrait, landscape or the same as the phone.
- [Burn-in protection](#burn-in-protection).
- Background color. The default is true black.
- [Start after reboot](#use-a-phone-as-a-permanent-clock).

### Sound

Choose a separate sound for every hour, every half hour and midnight. All are off until you choose one.

| Sound | Every hour | Every half hour | Midnight |
|---|---|---|---|
| Beep | Yes | Yes | Yes |
| Double beep, like a digital watch | Yes | Yes | Yes |
| Ding-dong | Yes | Yes | Yes |
| Strikes only | One per hour (3 at 3:00) | One | 12 |
| Westminster melody | Full, then one strike per hour | Short | Short, or full without strikes |

- **Listen first:** a sound plays when you choose it, and again when you tap it again. Choose Off to stop it.
- **Midnight** uses the hourly sound unless you choose another.
- **Flash with sound:** the background can flash white two times with every sound, so you also see it.
- **Quiet hours:** no chimes between the **Start** and **End** hours you choose. Turn on **Still play at midnight** to hear only the midnight sound in that time.

Chimes play only while the clock is open, at the phone's media volume. The app makes the sounds itself, so there are no sound files.

### Fonts and colors

- Fonts: the phone's system font, a sans or mono font with a slashed zero, or a digital font with segments.
- **Bold or regular** for the clock, date and battery. Regular digits are thinner, so they also light fewer pixels.
- Colors: sliders for color, strength and brightness, separately for the clock, date, battery and background.
- **New color every day:** the clock, date and battery can each get a different random color at midnight. New theme every day already does this, so these switches are disabled while it is on, and say so. Your color strength and brightness still apply.

### About tab

Shows the build number and date, a contact address, all features and gestures, the privacy points and the disclaimer. A button opens the license.

### Language

Day and month names can be in Indonesian, English or the phone's language. Everything else in the app is in English.

## Date format

The default is `dddd, dd-mmm-yyyy`, which shows "Sunday, 27-Dec-2026". Leave it empty to hide the date.

| Code | Example |
|---|---|
| `dddd` | Sunday |
| `ddd` | Sun |
| `dd` | 07 |
| `d` | 7 |
| `mmmm` | December |
| `mmm` | Dec |
| `mm` | 01 |
| `m` | 1 |
| `yyyy` | 2026 |
| `yy` | 26 |

## Burn-in protection

OLED and AMOLED screens can keep a permanent shadow of a picture that is always shown. LCD screens (also sold as LED) hardly have this problem.

| Mode | What it does | Use it for |
|---|---|---|
| Off | Nothing moves | LCD screens |
| Small movement (default) | Keeps the full size and shifts slightly. The middle of thick digits stays lit. | LCD screens, or short use on OLED |
| Strong at night, off by day | Uses Strong only in the night hours (**Start** and **End** under Night mode). By day, nothing moves. Night mode does not have to be on. If it is, its brightness is used. | Phones that show the clock mostly at night |
| Strong at night, small by day | The same at night, and small movement by day | OLED or AMOLED screens, when you want the big clock by day |
| Strong all day | Dims the clock, draws it at 75% size and moves it across the whole screen | OLED or AMOLED screens that show the clock for hours |

In a simulated 3-hour run in landscape, the most used pixel was lit 100% of the time with small movement and about 57% with Strong. No setting removes the risk completely. Low brightness and a black background help the most.

## Use a phone as a permanent clock

1. In the **Screen** tab, turn on **Start after reboot** and choose Max Clock as the home app.
2. In the phone's settings, set the screen lock to **None**. With a PIN or pattern, Android waits for you to unlock first.
3. On an OLED or AMOLED screen, set **Burn-in protection** to **Strong all day**.
4. If the phone has a battery limit such as 80%, turn it on, because the phone will always be plugged in. Apps cannot limit charging themselves. Read the [disclaimer](#disclaimer) first.

Max Clock is then the phone's home screen, so the Home button also opens it. To get the normal home screen back, turn **Start after reboot** off.

## Privacy

- The app asks for no permissions, so Android itself blocks it from going online.
- No tracking, no ads and no accounts.
- No Google services and no outside libraries. It works on phones without Google too.
- No services. The clock updates only while it is on the screen.
- Settings stay on the phone and are not included in Android's cloud backup.

Read the full [privacy policy](PRIVACY.md).

## Disclaimer

Use this app at your own risk. It comes without any warranty, and its makers are not responsible for:

- **Wrong time:** the clock shows the phone's own time, which may not be synchronized. Do not rely on it for anything critical.
- **Hardware failure:** keeping a phone on all the time can wear out its parts.
- **Battery damage:** a phone that is always plugged in can overcharge, overheat or swell, and in rare cases catch fire or explode. The app cannot control charging.
- **Display burn-in:** a picture that is always shown can leave a permanent mark. Burn-in protection lowers this risk but does not remove it.

**Stay safe:** use a good charger, keep the phone cool and uncovered, and turn on the phone's battery limit if it has one. If the phone gets hot or the battery swells, unplug it and stop using it.

## License

Max Clock is under the [MIT License](LICENSE). You can use, change and share it for free, but every copy must keep the copyright line and the license text.

The code was generated by [Claude](https://claude.com), an AI made by Anthropic, from the ideas and choices of DTA.

The fonts have their own license, below.

## Font licenses

The fonts are smaller versions of IBM Plex Sans, Intel One Mono and DSEG, with only digits, letters and common symbols. They are under the SIL Open Font License, which reserves the original names, so the changed fonts are called Max Sans, Max Mono and Max Digital. The full license text is in the app: open the **About** tab and tap **License**.
