# Jelly Orb

An interactive jelly orb for a landing page, built with Three.js (r170). No build step: open an `index.html` and it runs (it needs a network connection to load Three.js and lil-gui from cdn.jsdelivr.net).

Live: [jelly-orb.vercel.app](https://jelly-orb.vercel.app)

## Structure
- `jelly-landing/` — the live landing page: a mobile-first orb with five flavours (Glacier Mint, Sakura Mochi, Golden Honey, Taro Dream, Pearl Mist), a light/dark theme and sound. This is the folder Vercel deploys.
- `index.html` — the first one-page landing: full-screen orb, sound button and a settings panel (slider icon).
- `studio/` — Orb studio: a look-dev tool with a States mode (Rest, Listen, Think, Speak, Done, Error) and an Interaction mode.
- `explorations/` — directions we tried: glass-jelly, jelly-orb-states, grain-orb-states, bubble-orb-states.

## Interactions on the landing
- Move the mouse / touch: the core follows you and the shell bulges gently toward your finger.
- Tap: a dent and a ripple spread from where you tapped.
- Press and hold ~0.3 s, then drag: the jelly sticks to your finger; pull too far and it snaps back.
- Swipe on the background: spins with inertia. Scroll the wheel: the orb rolls and bounces.
- Type on the keyboard: small ripples. Leave it alone for ~10 s: the orb falls asleep, and wakes with a start when touched.

## Changing the look
- In the settings panel (root `index.html`): **Material** (Mochi / Frosted glass), **Palette** (Original, Matcha, Sakura, Yuzu, Taro, Soda), the **Colors** group and the detailed groups.
- The look is saved in the browser automatically. To lock it in for everyone: click **Copy JSON** and paste it into `const LOOK={...}` in `index.html`.
- In `jelly-landing/index.html`, `?old` in the URL shows the previous neutral light-theme background for comparison, and `HOVER_E` sets how lively the jelly gets from just moving the mouse over it.

## Run locally
Open an `index.html` directly, or run a static server:

```
npx serve .
```

To try it on a phone, open the `Network:` address that `serve` prints, with the phone on the same Wi-Fi.

## Deploy
Vercel project **jelly-orb**, connected to this repo: every push to `main` deploys to production, with Root Directory set to `jelly-landing`. Other branches get preview deployments.

## Before going to production
- Hide the settings panel and lock the look in `LOOK`.
- Self-host Three.js instead of using the CDN.
- Add device tilt (gyro) on phones; iOS needs to ask for permission with a tap.
