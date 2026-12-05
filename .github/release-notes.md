<p align="center"><img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/banner.webp" alt="Aishiteru" width="100%"></p>

<h1 align="center">Aishiteru Theme</h1>

<p align="center">A dark Re:Zero theme for SillyTavern.</p>

<p align="center"><img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/badges.webp" alt="SillyTavern 1.19+ · Version 1.0.1 · PC | phone" width="410"></p>

<p align="center"><a href="#install">Install</a> · <a href="#whats-inside">What's inside</a> · <a href="#animations">Animations</a> · <a href="#compatibility">Compatibility</a></p>

## What's new in 1.0.1

- **Local fonts.** PT Serif, Prata, Manrope and JetBrains Mono now ship with the theme instead of loading from Google Fonts. No more `@import` window during install, and the fonts work offline. Thanks to [Blackstareye](https://github.com/Blackstareye) for the pull request (#1)!
- Font licenses (SIL OFL) added next to the fonts in `assets/fonts/`.
- If the theme is already installed, it updates by itself.

This is my first theme. I made it mostly for myself, for my own chats, and at some point I decided to share it.

<p align="center"><img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/devices.webp" alt="PC and phone" width="100%"></p>

<p align="center"><img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/divider.webp" alt="" width="600"></p>

## What's inside

<table>
<tr>
<td width="50%" valign="top"><h3>Icons</h3><p>51 icons of my own for 64 SillyTavern buttons.</p></td>
<td width="50%" valign="top"><h3>Messages</h3><p>Message frames with shadow hands at the corners. Avatars get frames with hands too.</p></td>
</tr>
</table>

<details>
<summary>Chat on PC</summary>

<img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/pc-chat.webp" alt="Chat on PC" width="100%">

</details>

### Decorated reasoning block
Silver and gold clasps at the corners, an ornament under the title, thoughts in italic.

<p align="center">

<img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/reasoning.webp" alt="Reasoning" width="100%">

</p>

### Recent chats
On the welcome screen your recent chats show up as framed cards.

<p align="center">

<img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/recent.webp" alt="Recent chats" width="100%">

</p>

### Animations
Both take about half a second and are light enough for PC and phone.

| ![Send animation](https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/anim-send.gif) | ![Swipe animation](https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/anim-swipe.gif) |
|:---:|:---:|
| **Sending a message.** Satella's hand reaches out of the corner, closes and dissolves into miasma. | **Swiping.** Shadow whirlpools come from the corners with a thin crimson crack. |

### Pocket watch
The swipe counter is a pocket watch. On every swipe the hand spins counter-clockwise, back in time.

<p align="center">

<img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/anim-dial.gif" alt="Pocket watch" width="160">

</p>

### Backgrounds
For PC (1920x1080) and phone (1080x2340). Darkness, shadow hands reaching toward the centre, a silver-haired silhouette. The centre stays dark, so the text is easy to read.

### Phone
The phone has its own layout. The input row is compact. When extensions add a lot of buttons to the top bar (Horae and the like), it wraps into two even rows. Message buttons wrap instead of hiding.

<details>
<summary>Phone screenshot</summary>

<p align="center"><img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/phone-chat.webp" alt="Phone" width="360"></p>

</details>

<p align="center"><img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/divider.webp" alt="" width="600"></p>

## Install

You need SillyTavern 1.19 or newer. Works on PC and phone.

1. In SillyTavern open **Extensions** → **Install extension**.
2. Paste `https://github.com/Sumo1433/Aishiteru-Theme-ST` and press **Install**.
3. Press **F5**.

That's all. The extension uploads the backgrounds, imports the theme and applies it.

<details>
<summary>Manual install (from the archive)</summary>

Download `Aishiteru-Theme-ST-v1.0.1.zip` at the bottom of this page and unpack it into `data/default-user/extensions/` so you get an `Aishiteru-Theme-ST` folder. Then press **F5**.

This way the theme won't update by itself. For automatic updates, use **Install extension**.

</details>

When I update the extension, the installed theme and backgrounds update by themselves. If you edited the theme CSS yourself, your version is left alone.

<details>
<summary>Back to your old theme</summary>

**Extensions** → **Aishiteru Theme** → **Restore previous**.

</details>

<p align="center"><img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/divider.webp" alt="" width="600"></p>

## Compatibility

Checked with:
- Chat Top Bar (Top Info Bar)
- Quick Replies
- Extensions that add buttons to the top bar, like Horae

If something looks broken with another extension, write to me.

<details>
<summary>Good to know</summary>

- **Reduced motion.** All animations turn off if you enable Reduced Motion in SillyTavern or in your system settings.
- **High contrast.** In forced colors mode everything stays usable. I also checked text contrast.
- **Fonts.** PT Serif for reading, Prata for names, Manrope for the interface, JetBrains Mono for code. They come bundled with the theme, so nothing loads from Google and they work offline.
- **Phone.** Everything above works on the phone too, including the animations.

</details>

<p align="center"><img src="https://raw.githubusercontent.com/Sumo1433/Aishiteru-Theme-ST/ca7241af694e595245fc749265e3a57a7c7321c3/docs/images/divider.webp" alt="" width="600"></p>

## Fan project

This is a non-commercial fan project. Re:Zero and its characters belong to their rights holders. I just love the story.

## Contact

Telegram: [Deadsum](https://t.me/Deadsum). Send me bugs, ideas, or screenshots of how it looks on your setup.

