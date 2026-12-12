# MedPilot

**Always leave hospital with the lowest medical cooldown.**

Hospitalised and not sure whether to use a FAK, two SFAKs or a blood bag? MedPilot works it out for you.

## What it does

MedPilot adds a small panel to your **Items** page and your **faction armoury**. It has two buttons:

- **Medout**: gets you out of hospital with the lowest possible medical cooldown.
- **Full life**: gets you out of hospital *and* back to full life, again with the lowest possible cooldown.

It checks how many Morphine, FAK, SFAK and blood bags you **actually have** (or the armoury has, on the faction page), looks at every combination of those, and picks the one with the **lowest medical cooldown**. Each button shows the whole plan, for example **SFAK → Bag · 40m CD**, and which item it will use next.

Each click uses one item and the button moves straight on to the next, so you can **click through the whole plan as fast as you like**. Nothing runs in the background.

**Wait hint:** sometimes waiting a few minutes gives a cheaper plan. MedPilot shows when, e.g. **Wait 3m 20s → Bag · 30m CD**.

## Features

- Takes your **medical perks** into account (medical effectiveness, medical cooldown)
- Never plans past your maximum medical cooldown
- **Most life** (optional): when your med CD is too high for full life, heals you as far as it allows and shows where you end, e.g. **Most life → 65%**
- **Full life target** (optional): set it below 100% and the button becomes e.g. **Heal to 95%**, planning the lowest med CD that gets you to at least that life
- Blood bags are matched to your blood type, so it only uses bags you can take
- You choose which items it may use (Morphine / FAK / SFAK / Blood bags), separately for your items and the armoury
- Shows hospital time, med cooldown and life at a glance
- The wait hint counts the life you regenerate while you wait
- **Torn PDA** compatible, using the API key you already gave Torn PDA

## Setup

1. Install the script.
2. Open your **Items** page and click **⋮** on the MedPilot panel.
3. Paste a **Minimal** access API key (not needed on Torn PDA).
4. Set your blood type, choose which items it may use, and click **Save**.

On the faction page, open the **Armoury → Medical** tab once so MedPilot can read the stock, or click **Load medical inventory** when it asks.

## API key usage

MedPilot needs a **Minimal** access key. You can also see this in the script: click the **ⓘ** in its settings.

| | |
|---|---|
| **Data storage** | API key, latest bars/perks, inventory data and local item deductions, only locally |
| **Data sharing** | Nobody |
| **Purpose of use** | Personal medical cooldown and life planning |
| **Key storage & sharing** | Stored in your userscript manager (or provided by Torn PDA); sent only to the official Torn API |
| **Key access level** | Minimal: user bars/perks, own inventory and API key access level |

## Feedback

Bugs and ideas are welcome in the forum thread or via GreasyFork feedback.
