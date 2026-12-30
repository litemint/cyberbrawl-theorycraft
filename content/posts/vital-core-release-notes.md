+++
title = "VITAL//CORE 2.1 Release Notes"
date = "2026-12-30T19:00:00+09:00"
slug = "vital-core-release-notes"
draft = false
description = ""
summary = "Everything NEW in Cyberbrawl 2.1 VITAL//CORE in one place: how to unlock the 10 new cards, the new Arena set, the Stim mechanic, release event, new boss fights, and more."
tags = ["cyberbrawl", "vital-core", "release-notes", "cards", "theorycraft"]
categories = ["gaming", "reference"]
authors = ["kyungjin"]
authorDisplay = ["Fred Kyung-jin Rezeau"]
ShowToc = true
TocOpen = true
[cover]
image = "/img/vital-core.png"
alt = "vital-core-release-notes"
relative = false
hidden = true
+++

VITAL//CORE is version 2.1 of {{< extlink "https://cyberbrawl.io" "Cyberbrawl" >}}: a set of ten cards built around Health, and one new resource, Stim.

This page is the reference for the release. For the design behind the set, read [VITAL//CORE: Designing the Health Line in Cyberbrawl](/posts/vital-core-designing-health-line-cyberbrawl/).

{{< youtube zrIrPjzJpuU >}}

## At a glance

| | |
|---|---|
| Version | 2.1.0 |
| New cards | 10: eight available at release, two arriving with bosses |
| New resource | Stim |
| New Spec | Vitality Spec |
| Ladder unlocks | 6 cards, from High Warlord to Legend |
| Release event | Win 50 ranked battles with Vitality Spec. Until January 31 |
| Craftable | Remote Leech and Auto Injector, 100 ION each |
| Arena set | The eight released cards join it |
| Boss fights | New augment: Bloodless |
| Coming next | 2 World Bosses, 7 Solo Gauntlet bosses, a new Hero, Signature Card Backs |

## The cards

| Card | Tier | Text | How to get it |
|---|---|---|---|
| Vitality Spec | Common | +15 Max Health. Passive. | Reach Master |
| Bio Implant | Common | +5 Max Health. No Armor. Passive. | Reach Grandmaster |
| Bio Sync | Common | Match enemy Health and Max Health. Passive. | Reach Grandmaster |
| Stim Implant | Common | +1 Stim on your turn (max 10). Passive. | Reach Hero |
| Auto Injector | Common | +1 Stim (max 10). Passive. | Release event, or craft for 100 ION |
| Remote Leech | Common | Drain 15 Energy. Restore Health equal to Energy stolen. | Release event, or craft for 100 ION |
| Bloodletting | Common | Both players lose 10 Health. | Reach High Warlord |
| Necrosis | Epic | Both players lose 2 Health each turn. | Reach Legend |
| Static Shock | Legend | 9 Damage. Static: resists 75% of drains. | Coming with the first VITAL//CORE Solo Gauntlet boss |
| Time Loop | Legend | Replay a random card you played this battle. | Coming with the Parasite World Boss |

Every card, live from the game: {{< extlink "https://cards.cyberbrawl.io" "cards.cyberbrawl.io" >}}.

## Stim

{{< card code="CARD00094" width="200px" >}}
{{< card code="CARD00087" width="200px" >}}

Stim is a number from 0 to 10.

**The rule: restoring Health while you have no Armor releases your Stim as Energy.** Every card in your hand gains Energy equal to your Stim.

| Question | Answer |
|---|---|
| How do I gain Stim? | **Stim Implant** gives +1 on each of your turns. **Auto Injector** starts the battle with 1. |
| Is Stim spent on release? | No. At 6 Stim, every release is +6 Energy on every card in your hand. |
| How often can it release? | Once per card played. |
| What counts as restoring Health? | Any heal that really restores Health: a Repair card, **Repair Droid**'s +2 Health on your turn, **Remote Leech**, the Symbiotic Link perk. |
| What if I am at full Health? | Nothing is restored, so nothing is released. |
| What if I have Armor? | Stim keeps climbing, but nothing is released. You must have no Armor once the card is played. The Stim number turns red while it is held. |
| Does gaining Stim release it? | No. Only a heal does. |
| What is the cap? | 10. |

## Health loss: Necrosis and Bloodletting

{{< card code="CARD00089" width="200px" >}}
{{< card code="CARD00093" width="200px" >}}

**Necrosis**

- Both players lose 2 Health at the end of every move, whoever moves, from the move it is played.
- It stacks. Each Necrosis played, by either player, adds 2 more.
- It can kill.
- If both players reach 0 Health on the same move, there is no draw: the player who played Necrosis last wins.
- **Half Life** cures it: its heal goes through and every Necrosis in play ends, on both sides.

**Bloodletting**

- Both players lose 10 Health, at once.
- It goes past Armor and Absorb.
- It never takes a player's last Health: it stops at 1.

## Card notes

| Card | Notes |
|---|---|
| Vitality Spec | A Spec, so it takes the deck's Spec slot: one Spec per deck. You start at 45 Health and keep your Armor. |
| Bio Implant | Removes all your starting Armor, the Armor of your Spec included. |
| Bio Sync | At the start of the battle, your Health and Max Health are set to your opponent's, higher or lower. No effect in boss fights. |
| Stim Implant | The Stim gain does not need you to be without Armor. Only the release does. |
| Auto Injector | The 1 Stim is there from the first turn. With **Stim Implant**, you are one turn ahead. |
| Remote Leech | A drain of 15. The Health restored cannot go over your Max Health. The overheal counts for the Trial by Ordeal perk. |
| Static Shock | Keeps 75% of its own Energy when it is drained, rounded up, from either side's drains. |
| Time Loop | Replays a random card from the ones you played this battle. Never another Time Loop. With nothing played yet, it does nothing. |

### Cards changed with the set

These changes came with the 2.0.21 prototypes and stay in 2.1.

| Card | Now |
|---|---|
| Equality | Matches the enemy's Health and Max Health. |
| Resilience | Resets your Health to your Max Health, not just to 30. |
| Half Life | Also cures Necrosis. |

### Perks that work with the Health line

Both come from the ORIGINS Solo Gauntlet.

| Perk | From | Effect |
|---|---|---|
| Trial by Ordeal | Defeat Overmind | Any heal over Max Health grants 1 Absorb (max 5). |
| Symbiotic Link | Save Subject Zero | Energy drains restore 1 Health per 5 stolen. This heal releases Stim like any other. |

## How to get the cards

### Ladder unlocks

| Rank | Stars | Card |
|---|---|---|
| High Warlord | 100 | Bloodletting |
| Master | 105 | Vitality Spec |
| Grandmaster | 110 | Bio Implant, Bio Sync |
| Hero | 115 | Stim Implant |
| Legend | 120 | Necrosis |

If you already reached the rank this season, the card is yours at your next login. The ranks and their stars: [Ladder and ranks](/docs/play/ranks/).

### Release event

| | |
|---|---|
| Goal | Win 50 ranked battles with **Vitality Spec** in your deck |
| Reward | **Remote Leech** and **Auto Injector** |
| Ends | January 31 |
| Where | The Quests panel, from the VITAL//CORE poster |

- Only ranked wins count: no practice, Arena, duel, tournament or boss battle.
- The count is kept for the whole event. It does not reset with the season.
- Vitality Spec unlocks at Master, so the event starts there.

### Crafting

**Remote Leech** and **Auto Injector** can be etched in the Beam for 100 ION each, from release day and at any rank. You do not need to wait for the event, or to reach Master.

How etching works: [Etch a card yourself](/posts/etch-a-cyberbrawl-card-with-zero-knowledge-on-stellar/). How ION is made: [Crafting: The Forge](/docs/play/forge/).

## Arena set

The eight released cards join the Arena set: Vitality Spec, Bio Implant, Bio Sync, Stim Implant, Auto Injector, Remote Leech, Bloodletting and Necrosis.

Arena decks are free of rank and ownership, so every player can build with them now, in:

- Arena practice
- Tournaments in the {{< extlink "https://nexus.cyberbrawl.io" "Battle Nexus" >}}
- Every boss fight, Solo Gauntlet and World Boss

**Static Shock** and **Time Loop** are not in the Arena set.

## Boss fights

### Bloodless

A new boss augment. **Immune to Necrosis and Bloodletting.**

A Bloodless boss loses no Health to either card. You still lose yours. The augment is listed in the Augments box of the battle.

| Boss | Bloodless |
|---|---|
| The Ironclad | Yes |
| ./daemon | Yes |
| Biohazard | Yes |
| Singularity | Yes |
| Echo | Yes |
| Overmind | Yes |
| Subject Zero | No |
| Anomaly (World Boss) | Yes |
| Bastion (World Boss) | Yes |

### Other rules in a boss fight

| Card | In a boss fight |
|---|---|
| Bio Sync | No effect. |
| Equality | Your Health becomes the boss's Health, up to your own Max Health. Your Max Health does not change. |
| Half Life | Heals, but does not cure Necrosis. |

## The Stim deck

The archetype the set was built around: no Armor, a large Health pool, and an Energy engine that grows through the fight.

- **Passives:** Vitality Spec, Repair Mastery, Bio Implant, Stim Implant, Repair Droid
- **Favorite:** Necrosis
- **Cards:** Bloodletting, Half Life, Tactical Heal, Blood Pact, Justice, Energy Catalyzer, Remote Exploit, Remote Execution

Every card of it is in the Arena set, so the same list works in both modes.

| Mode | Deck code |
|---|---|
| Ranked | `CBCAHAWDIRCQNBWHBIIRLFSXC5LYAQU` |
| Arena | `CBCQHAWDIRCQNBWHBIIRLFSXC5LYAQU` |

Open it in the Deck Builder: {{< extlink "https://decks.cyberbrawl.io/CBCAHAWDIRCQNBWHBIIRLFSXC5LYAQU" "Ranked" >}} or {{< extlink "https://decks.cyberbrawl.io/CBCQHAWDIRCQNBWHBIIRLFSXC5LYAQU" "Arena" >}}. Paste a code in the game's deck screen to import it.

What the best decks on the ladder play: {{< extlink "https://meta.cyberbrawl.io" "meta.cyberbrawl.io" >}}.

## The Lab

The VITAL//CORE prototypes leave {{< extlink "https://lab.cyberbrawl.io" "the Lab" >}} for production.

**Static Shock**, **Remote Leech** and **Time Loop** were suggested by players and tested in the Lab. Thanks to hwamni (cybercityarcade), oh9v8a (cyber356) and jieun2 (Jieun), who earned their Cardsmith badge.

## Coming next in VITAL//CORE

| | |
|---|---|
| World Boss: Parasite | Unlocks **Time Loop**. |
| World Boss: Outbreak | Unlocks **Deane, The Biohacker**. |
| Solo Gauntlet | 7 new bosses. The first is **Rupture, The Bloodhound**, and the first of them unlocks **Static Shock**. |
| New Hero | **Deane, The Biohacker**. His Hero power, **Serum**, releases your Stim on demand, once per battle. |
| Signature Card Backs | Sigil Engraving: your own card back, engraved with your art, through a new Stellar smart contract. |

The full roadmap: {{< extlink "https://cyberbrawl.io/roadmap" "cyberbrawl.io/roadmap" >}}.

## Where to play

| Platform | Link |
|---|---|
| Web | {{< extlink "https://cyberbrawl.io" "cyberbrawl.io" >}} |
| Android | {{< extlink "https://play.google.com/store/apps/details?id=com.litemint.cyberbrawl" "Google Play" >}} |
| Windows | {{< extlink "https://apps.microsoft.com/detail/9N43TPHZ8G86" "Microsoft Store" >}} |

### Links

- The design article: [VITAL//CORE: Designing the Health Line in Cyberbrawl](/posts/vital-core-designing-health-line-cyberbrawl/)
- The cards: {{< extlink "https://cards.cyberbrawl.io" "cards.cyberbrawl.io" >}}
- The Deck Builder: {{< extlink "https://decks.cyberbrawl.io" "decks.cyberbrawl.io" >}}
- The Lab: {{< extlink "https://lab.cyberbrawl.io" "lab.cyberbrawl.io" >}}
- The Meta: {{< extlink "https://meta.cyberbrawl.io" "meta.cyberbrawl.io" >}}
- Discord: {{< extlink "https://litemint.gg" "litemint.gg" >}}
