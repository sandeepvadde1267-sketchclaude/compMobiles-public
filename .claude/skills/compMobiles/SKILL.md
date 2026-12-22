---
name: compMobiles
description: Compare two or more mobile phones on full hardware and software specs, ask the user's priorities and age group, rank the phones and recommend the best and best-value one. Use when asked to compare phones or mobiles, suggest a phone, or compMobiles.
---

# compMobiles

1. **Read `Memory.md` first** and follow every rule in it.
2. **Get the phones.** If the user hasn't listed the phones to compare, ask for them.
3. **Search the web** for every hardware and software spec of each phone: price, chipset, RAM/storage, display, rear and front cameras, battery and charging, speakers/audio, build, weight, water resistance, connectivity (5G, Wi-Fi, Bluetooth, NFC), OS and skin, years of OS and security updates, and launch date. Prefer official brand pages, then trusted spec sites (GSMArena and similar). Use the variant sold in India unless the user says otherwise.
4. **Ask the user**, in one message:
   - Priorities, most to least important: **Battery, Camera, Display, Sound, UI experience**.
   - Age group: **Intermediate, Undergraduate, Employee, Middle-Aged, Grandparents**.
5. **Compare and rank.** Score each phone against the priorities and the age group's needs, for example simple UI and loud sound for Grandparents, or camera and value for Undergraduates. With 2 or more phones, rank every phone. Pick the **Best overall** and the **Best value for money**.
6. **Show the output in the chat** in this format:

```markdown
## Specifications
| Spec | Phone A | Phone B |
|---|---|---|
| Price | | |
| Chipset | | |
| RAM / Storage | | |
| Display | | |
| Rear camera | | |
| Front camera | | |
| Battery / Charging | | |
| Sound | | |
| OS / Updates | | |
| Build / Weight / IP rating | | |
| Connectivity | | |

## Ranking
1. **Phone A**: one-line reason
2. **Phone B**: one-line reason

## Recommendation
- **Best overall:** Phone A
- **Best value for money:** Phone B
- **Why:** 2–3 short bullets tied to the user's priorities and age group.
```

7. **Send a notification** through the Claude app with `PushNotification` (load it with `ToolSearch` first). Name the winner, the best-value phone and a one-line reason, e.g. `compMobiles: Phone A wins (best battery and camera for an Undergraduate). Best value: Phone B.`
