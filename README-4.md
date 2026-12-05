# Visual Journal

**Blessing Muchirahondo: session musician, photographer and videographer in Johannesburg, South Africa.**

Live site: [blvssng.github.io/Visualjournal](https://blvssng.github.io/Visualjournal/)

---

## About this project

Visual Journal is my personal portfolio. It brings two sides of my work into one site: music first, then photography and video.

Music comes first because producers want to hear what you have done before anything else. The visual side follows, covering photography and short-form video for live events, travel, architecture and brands.

## At a glance

| | |
|---|---|
| Music | 10+ years, self-taught on piano, then bass, then acoustic and electric guitar |
| Genres | Gospel, R&B, pop, neo soul, Afro jazz, Afrobeats |
| Visual work | 5+ years of photography, plus video editing and short-form content |
| Instagram | 8,000 followers, 13.6k average reach per post ([@blvssng](https://www.instagram.com/blvssng)) |

## Who it is for

- **Producers and artists** looking for a session musician on piano, bass, acoustic guitar or electric guitar.
- **Agencies and brands** that need event, travel or brand photography and short-form video.
- **Collaborators** in the South African music and creative scene.

## What is on the site

- **Music:** the instrument progression, the genres I play, and a covers and reels section where producers can watch what I play.
- **Visual:** a signature shot from a live concert, a sliding "One Pixel At A Time." band, and a collage of selected work that opens a full 16-photo catalogue.
- **About:** my background across music and visuals, with skills and services.
- **Process:** how a visual project runs from brief to delivery.
- **Contact:** email, Instagram and LinkedIn, with a "Working on a track?" prompt for music enquiries.

## My aim

I want this portfolio to do one job: make it easy for someone to hear and see what I can do, then get in touch.

As a session musician, I want producers and artists to be able to book me for piano, bass and guitar parts. As a photographer and videographer, I want brands and agencies to see the same attention to detail in still and moving work.

Music and visuals are one practice for me. The two taglines say it: *One Note At A Time* and *One Pixel At A Time.*

## Built with

- HTML5, CSS3 and vanilla JavaScript. No frameworks and no build step.
- [Syne](https://fonts.google.com/specimen/Syne) and [DM Sans](https://fonts.google.com/specimen/DM+Sans) from Google Fonts.
- Images embedded in the page, so the whole site is a single `index.html`.
- Hosted on GitHub Pages.

Design notes: a dark theme, a piano keyboard strip that responds to the cursor, sliding headline bands, a keyboard-friendly photo lightbox, a responsive layout, and support for reduced motion.

## Project structure

```
.
├── index.html   # the whole site: markup, styles, scripts and images
├── media/       # optional: cover reel videos (create it when you add reels)
└── README.md
```

## Adding cover reels

The covers and reels section is driven by a small list near the bottom of `index.html`. Put each video in a `media/` folder, then add an entry:

```js
const MUSIC_REELS = [
  { src: 'media/cover-1.mp4', poster: 'media/cover-1.jpg', title: 'Song title', meta: 'Piano · Neo soul' },
];
```

`poster` is optional. Reels appear in the order listed. While the list is empty, the section shows a link to my Instagram instead.

## Running locally and deploying

There is nothing to install. Open `index.html` in a browser.

To publish with GitHub Pages: push to the `main` branch, then go to **Settings → Pages** and choose **Deploy from a branch**, with `main` and the `/ (root)` folder.

## Contact

- Email: [muchirahondo43@gmail.com](mailto:muchirahondo43@gmail.com)
- Instagram: [@blvssng](https://www.instagram.com/blvssng)
- LinkedIn: [Blessing Muchirahondo](https://www.linkedin.com/in/blessing-muchirahondo-21a150251/)

## Rights

© 2026 Blessing Muchirahondo. All rights reserved. The photography is my own work. Please do not reuse it without permission.

<!-- Add credits for the background artwork here once the artists and licences are confirmed. -->
