<div align="center">

<img src="time/og.jpg" alt="Book time with Sai. Sai's face as a doge, a low battery and a sleepy emoji, around a glowing ring." width="100%" />

# time.5aitec.com

**Drive a tiny car. Grab a slot.**

**Hosted version:** https://time.5aitec.com · copy on GitHub Pages: https://saitec.github.io/time/

<img src="docs/media/pane.gif" alt="The booking pane opens over the world. Sai's face flips through stickers, each with its own line, then I booked it turns into See you soon with faces raining." width="100%" />

</div>

```
        ╭───────────────────────────────╮
        │  you land next to my clock.   │
        │  the pane pops open.          │
        │  pick a slot. i show up.      │
        ╰───────────────────────────────╯
```

---

## watch it move

<table>
<tr>
<td width="50%"><img src="docs/media/book.gif" alt="On a phone: tap Sai's face, it flips, pick 5:00 PM, book, a lime cat face with a check, faces rain" /></td>
<td width="50%"><img src="docs/media/share.gif" alt="A chat: someone asks how to book, the link is sent, the preview card unfurls with the faces" /></td>
</tr>
<tr>
<td><sub><b>book it on a phone.</b> tap my face. it flips. pick a slot. done.</sub></td>
<td><sub><b>paste the link anywhere.</b> the card unfurls with my faces.</sub></td>
</tr>
<tr>
<td><img src="docs/media/faces.gif" alt="Faces peek in from the screen edges while you drive, one screams on a honk, then faces rain" /></td>
<td><img src="docs/media/edge.gif" alt="Top-down: the car heads for the glowing ring, slows in the soft zone and curves back inside" /></td>
</tr>
<tr>
<td><sub><b>my face is hiding in 61 places.</b> it peeks. it screams when you honk.</sub></td>
<td><sub><b>no walls.</b> the ring glows. it eases you back.</sub></td>
</tr>
</table>

<div align="center">
<img src="docs/media/phone.gif" alt="The pane on a phone: clocks, overlap bar, calendar, then See you soon" width="320" />

<sub>on a phone it's one sheet. thumb-sized buttons. no scroll on the face.</sub>
</div>

---

## how it comes to life

```
   saitec/racing-sim                 the whole folio, a world you drive through
          │
          │  npm run build:time      same code, time mode:
          │                          one ring, one pane, only the clock zone
          ▼
   saitec/time  ──────────────▶  time.5aitec.com
          │
          ├─ the pane         my clock, yours, when we overlap
          ├─ the calendar     my real Google Calendar slots
          ├─ the ring         soft edge, glows as you get close
          ├─ the TV           my clock live. bump it twice.
          └─ 61 faces         shuffled. none repeat till you've seen them all.
```

The slots come straight from my Google Calendar.
The source lives in [saitec/racing-sim](https://github.com/saitec/racing-sim).
Run `npm run build:time` there and copy `dist/` here.

**Guides:** [How to change something](CONTRIBUTING.md) · [notes for agents](AGENTS.md) · [whose work we use](THIRD-PARTY.md)

<sub>In the GIFs the calendar is a stand-in, so no real slots show. On the site it's the live one.</sub>

p.s. bring one weird idea.
