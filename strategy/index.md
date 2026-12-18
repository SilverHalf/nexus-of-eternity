---
layout: page
title: Strategy
nav_order: 3
---

[Return to Home](../index.html){: .btn} [Mechanical Reference](../mechanics/index.html){: .btn}
{: .center}

# Strategy Guide
{: .no_toc}

<details>
<summary><b>Table of Contents</b></summary>
<div markdown=block>
1. TOC
{:toc}
</div>
</details>

The standard strategy for the Nexus of Eternity focuses on precise positioning and well-timed defensive utility. This guide is a written version of this <img class='inline youtube'> [video guide](https://www.youtube.com/watch?v=NNYx8mR8HwI) by *Wolf*, and contains both general considerations and a play-by-play walkthrough of the entire encounter.


#### Main Points
{: .no_toc}
- A large amount of defensive utility is required to manage Vloxx's attack variety. Projectile management and <img class='inline stability'> [Stability] are common failure points. Compositions are strict as a result.
- Vloxx deals a great amount of damage, which increases as the fight goes on. Proper healing and defensive capabilities are essential.
- Groups must constantly cleave [Champion Weapons] to counteract Vloxx's passive <img class='inline empowered'> [Empowered] gain.
- Vloxx randomly selects a <img class='inline fixate-icon'> [Fixate] to focus with mechanics. This forces groups to adapt based on the target, especially for [solving greens](#solving-greens) and [opposition tanking](#opposition-tanking).

<img class=divider>

## General Information

Vloxx as an enemy has a large selection of attacks. However, he only has access to a subset of these at any time depending on his equipped weapon, which in turn depends on the phase of the encounter.

```mermaid
flowchart LR
    %%{init: {'themeVariables': { 'edgeLabelBackground': 'transparent'}}}%%
    linkStyle default stroke:#7fdefd,stroke-width:3px,color:#7fdefd,font-size:13px,background-color:#000000
    classDef invis fill:#000000,stroke:#000000,color:#000000
    classDef green fill:#00540d,stroke-width:0,color:#fff
    classDef blue fill:#0072c9,stroke-width:0,color:#fff
    classDef default fill:#000000,stroke:#7fdefd,color:#7fdefd

    phase1("`100% - 70%
    Staff`")
    phase2("`70% - 40%
    Spear`")
    phase3("`40% - 10%
    Sword`")
    phase4("`10% - 0%
    Perfect Form`")

    phase1 --> phase2
    phase2 --> phase3
    phase3 --> phase4

    click phase1 "../mechanics/index.html#100---70---staff-phase"
    click phase2 "../mechanics/index.html#70---40---spear-phase"
    click phase3 "../mechanics/index.html#40---10---sword-phase"
    click phase4 "../mechanics/index.html#10---0---perfect-form"

```
{: .center}
As a result, all four phases feature different mechanics and thus play quite differently:

- The [Staff Phase] concentrates on positioning to facilitate cleaving the [Champion Staff].
- The [Spear Phase] has a large focus on projectile disruption and the overlap between [Worldpiercer] and [Cosmic Charge] with [Greens].
- The [Sword Phase] emphasizes <img class='inline fixate-icon'> [Fixate] positioning to manage the huge incoming damage from [Excision Extremis].
- The [Final Phase] combines attacks from all previous phases, and is played differently depending on whether the encounter is in Challenge or Legendary mode.

---

### <img class='inline empowered'> Empowered and Weapon Management

Vloxx, similarly to other bosses such as [Cerus](https://silverhalf.github.io/temple-of-febe/) and [Greer](https://silverhalf.github.io/mount-balrior/greer/overview.html), will *actively* gain <img class='inline empowered'> [Empowered] stacks whenever players fail mechanics. However, unlike these other encounters, Vloxx also has several sources of *passive* gain. Left alone, the boss will gradually accumulate <img class='inline empowered'> [Empowered] until the squad wipes, due to either damage or enrage.

{: .note}
Remember that <img class='inline empowered'> [Empowered] also reduces incoming damage, unlike in other encounters.

As a result, it is not sufficient to play the encounter without failing mechanics: groups are forced to actively reduce the number of <img class='inline empowered'> stacks on the boss by engaging with the <img class='inline ascension'> [Ascension] mechanic. This results in significant strategic considerations in order to efficiently aggro any [Champion Weapons] to the boss, cleave them down and CC them.

When done correctly, this results in weapons granting fewer <img class='inline empowered'> [Empowered] and provides a steady source of <img class='inline ascension'> [Ascension] to offset any further gains.

---

### Solving Greens

[Judgement of Eternity], mostly known as [Greens], is one of the encounter's more challenging mechanics. This attack is present in all four phases, and requires careful attention and some improvisation to solve reliably.

Since greens are only assigned to the <img class='inline fixate-icon'> [Fixate] and closest players, two common strategies exist for this mechanic:
- [Anchor Greens](../mechanics/index.html#strategy-anchors) assigns two players, called *anchors*, to bait the mechanic.
- [Subgroup Greens](../mechanics/index.html#strategy-subgroups) has four people (an entire subgroup minus the healer) bait the mechanic.

{: .note}
Click on the links above to view in-depth descriptions for both strategies.

<div class="alt-row-container">
<div class="strategy bordered" markdown=block>
#### [Anchor Baiting](../mechanics/index.html#strategy-anchors)
{: .no_toc .center}

<img class=warn> Almost exclusive to the EU region. <br>
<img class=pro> Greens know where to go in advance.<br>
<img class=con> Chaotic if not baited correctly. 
</div>
<div class="strategy bordered" markdown=block>
#### [Subgroup Baiting](../mechanics/index.html#strategy-subgroups)
{: .no_toc .center}

<img class=warn> Almost exclusive to the NA region. <br>
<img class=con> Requires a green to move after baiting. <br>
<img class=pro> More reliable baiting of greens.

</div>
</div>

Groups should decide on the strategy beforehand, and assign players to their specific roles.
- For [Anchor Greens](../mechanics/index.html#strategy-anchors), choose two *anchors* and the *float*. Assign two additional players to each anchor, so that three people are in each group.
- For [Subgroup Greens](../mechanics/index.html#strategy-subgroups), choose which subgroup is *melee* and which is *ranged*. Choose one non-heal player from the *ranged* subgroup to be the *float*.

---

### Projectile Management

Projectile management is extremely useful on Vloxx, but must be used with care and at the appropriate moments.

In the first phase, any reflection or nullification can be extremely dangerous due to [Eternal Reflection]. This skill will generate extreme AoE damage when hitting these effects, easily leading to <img class='inline invuln'> [Downstates]. Groups will generally avoid using any projectile nullification in this phase except when they are absolutely certain that it will not overlap with this mechanic, such as at the very beginning of the fight.

In phase 2, [Raging Storm] requires at least 20 seconds of continuous coverage to prevent both the <img class='inline knockback'> [Knockback] and the formation of dangerous pools under the group. This is usually done either by running a *solo bubble*, such as a heal <img class='inline vindicator'> [Vindicator], or by setting up a *rotation* with at least three sources of projectile negation. This is usually done using <img class='inline scourge'> [Scourges] running <img class='inline cpc'> [Corrosive Poison Cloud], with <img class='inline feedback'> [Feedback] from the healers as a backup.

In the final phase, [Raging Storm] is cast continuously every three seconds, without any interruptions. This requires permanent projectile reflection (outside of legendary mode), which can again be done with a solo bubble or with three rotating casts of <img class='inline cpc'> [Corrosive Poison Cloud]. This frees up <img class='inline feedback'> [Feedback] for the side groups during [Greens].

---

### Markers

Markers are commonly used in order to highlight specific positions in the arena:

- <img class='inline arrow'> is used to show the [Champion Staff]'s spawn position.
- <img class='inline circle'> highlights the position the <img class='inline fixate-icon'> [Fixate] has to stack on at the beginning of the [Spear Phase].
- <img class='inline triangle'> is used to highlight the stacking position for the final phase.
- <img class='inline heart'> and <img class='inline square'> are purposely not used, as these markers are often given to the *anchors*.

This guide will use these positions as a reference for the strategy.

<details>
<summary>Download Markers</summary>
<div markdown=block>
#### [Blish HUD](https://blishhud.com)
{: .no_toc}

The following code can be pasted into the [Commander Markers](https://blishhud.com/modules/?module=Manlaan.CommanderMarkers) module.
```
eyJlbmFibGVkIjp0cnVlLCJuYW1lIjoiTWFya2VycyIsImRlc2NyaXB0aW9uIjoiZGVzY3JpcHRpb24iLCJtYXBJZCI6MTYzOCwidHJpZ2dlciI6eyJ4IjowLjAsInkiOjAuMCwieiI6MC4wfSwibWFya2VycyI6W3siaSI6MiwiZCI6Im1hcmtlciBuYW1lIiwieCI6MzA3LjU2ODEsInkiOjM5NS40NzcwODEsInoiOjMxNC44ODA0NjN9LHsiaSI6MSwiZCI6bnVsbCwieCI6MzAxLjA3MTc3NywieSI6NDA4LjYxNiwieiI6MzE0LjgzNzM3Mn0seyJpIjo2LCJkIjpudWxsLCJ4IjozMDcuNTY4MSwieSI6Mzk1LjQ3NzA4MSwieiI6MzE0Ljg4MDQ2M30seyJpIjo1LCJkIjpudWxsLCJ4IjozMDcuNTU3NjQ4LCJ5IjozOTUuNzE3MywieiI6MzE0Ljg1NTEzM30seyJpIjo3LCJkIjpudWxsLCJ4IjozMDIuMDE2NTcxLCJ5IjozODguODAxMDU2LCJ6IjozMTQuODM3NDMzfSx7ImkiOjMsImQiOm51bGwsIngiOjIxNy4yMzY0NSwieSI6NDAxLjA5NDIsInoiOjMxNC4xNDcyNDd9LHsiaSI6NCwiZCI6bnVsbCwieCI6MjE4LjA5MDI0LCJ5IjozOTEuMTM2NywieiI6MzE0LjI1NX0seyJpIjo4LCJkIjpudWxsLCJ4IjoyMDguMTg1MDg5LCJ5IjozOTUuNDU1MzIyLCJ6IjozMTQuMDQ5MTY0fV19
```

#### [Taimi HUD](https://taimihud.com)
{: .no_toc}

You can download a marker pack [here](./vloxx.markers). Place it in the `.../Guild Wars 2/addons/Taimi/markers` folder to load it in-game.
</div>
</details>


<img class=divider>

## Composition

Groups attempting to clear the Nexus of Eternity will benefit from a large amount of defensive utility, including:

- *Projectile Negation*: permanent coverage for CM, or at least 20 seconds of continuous duration for LCM.
- <img class='inline stability'> [Stability]: multiple stacks on a medium cooldown.
- Group <img class='inline stunbreak'> [Stunbreak]: on a medium-long cooldown.
- <img class='inline superspeed'> [Superspeed]: very useful since the encounter has a lot of movement.
- *Cleave*: to manage [Champion Weapons] and split phases efficiently.
- *Crowd Control*: necessary for [Champion Weapons], [Champion Elementals] and for Vloxx's large <img class='inline defiance'> [Defiance Bar] after every split phase.
- High *Survivability* and *Healing*: the boss will deal high damage towards the end of the fight due to <img class='inline empowered'> [Empowered].
- *Condition Cleanse*: most of Vloxx's attacks apply some form of damaging or debilitating condition.

Looking at this daunting list of requirements, one can understand why <img class='inline troubadour'> [Troubadour] is the ubiquitous defensive support on this encounter. Its strong healing output, large boon radius and incredible utility with skills such as <img class='inline rogue'> [Tale of the Honorable Rogue], <img class='inline marshal'> [Tale of the Valiant Marshal] and <img class='inline august-queen'> [Tale of the August Queen] make it stand head and shoulders above any alternatives. It can also run with a [Celestial] build to improve damage output at the cost of some healing power.

As a result of <img class='inline troubadour'> [Troubadour]'s dominance, offensive supports will almost always bring <img class='inline alacrity'> [Alacrity]. Common picks include <img class='inline evoker'> [Evoker], <img class='inline luminary'> [Luminary] and <img class='inline amalgam'> [Amalgam]. <img class='inline specter'> [Specter] is also a viable pick as it provides large amounts of CC when running spear, but is not as common due to its significant damage handicap compared to its alternatives.

Common strategies cover projectile negation by running at least three <img class='inline scourge'> [Scourges] with <img class='inline cpc'> [Corrosive Poison Cloud] (two in Legendary Mode). These also bring additional utility for the encounter, such as <img class='inline epidemic'> [Epidemic] and large amounts of condition cleanse. Alternatively, some groups will run a heal <img class='inline vindicator'> [Vindicator] to cover projectile negation on its own, pairing it with a [Celestial] <img class='inline troubadour'> [Troubadour].

The encounter generally favours *condition damage*, since phases are long and conditions will keep ticking on the boss for some time after the beginning of each split phase. Condition builds also have the advantage of [Trailblazer] gear, granting them massively improved survivability in exchange for a moderate DPS loss.

<img class=divider>

## First Phase

In this phase, Vloxx will wield his staff and have access to [staff skills](../mechanics/index.html#staff-attacks). These feature a large amount of projectiles, which should be dodged or healed, but ideally not reflected due to the risk of interacting with [Eternal Reflection].

{: .note}
The mechanic order described in this phase is the standard that most players will see in most pulls. However, Vloxx can self-interrupt if he's forced to move, resulting in a new order. This can be avoided by maintaining constant <img class='inline immobile'> [Immobile] uptime.

#### Before the Fight
{: .no_toc}
- Place down [markers].
- Decide on a [green strategy](#solving-greens). Divide the squad into groups based on the strategy.
- Set up a [rotation](#projectile-management) for projectile management in phase 2 and phase 4.
- Assign one <img class='inline feedback'> [Feedback] or <img class='inline cpc'> [Corrosive Poison Cloud] to each green for phase 3.

---

#### Opening Sequence

```mermaid
flowchart LR
    %%{init: {'themeVariables': { 'edgeLabelBackground': 'transparent'}}}%%
    linkStyle default stroke:#7fdefd,stroke-width:3px,color:#7fdefd,font-size:13px,background-color:#000000
    classDef default fill:#000000,stroke:#7fdefd,color:#7fdefd

    greens("`<img class='medium greens'> Greens`")
    curse("`<img class='medium curse'> Surrounding Curse`")
    orb("`<img class='medium orb'> Annihilating Orb`")
    pools("`<img class='medium pools'> Pools`")

    greens --> curse
    curse --> orb
    orb --> pools
```

{: .note}
Not pictured in the diagram above are various casts of [Eternal Reflection], which are common enough that representing them would be counterproductive.

Begin the fight by having one person walk into the arena and then immediately exit. They will gain the initial <img class='inline fixate-icon'> [Fixate], and the whole squad will be teleported to the middle of the arena without having to walk in. This also ensures that only the <img class='inline fixate-icon'> [Fixate] will get a [green], since everyone else will be out of range.

After the green pops, the <img class='inline fixate-icon'> [Fixate] should stand on <img class='inline circle'> to bait [Annihilating Orb] towards the [Champion Staff] on <img class='inline arrow'>. Healers should provide <img class='inline stability'> [Stability] for this mechanic using <img class='inline marshal'> [Tale of the Valiant Marshal] as it will be off-cooldown when required. <img class='inline august-queen'> [Tale of the August Queen] should also be used to protect players from the boonstrip under the orb.

{: .note}
Projectile negation can be used here to block the first [Surrounding Curse] from Vloxx if players don't want to use <img class='inline august-queen'> [Tale of the August Queen] for any reason.

<img class=center width='80%' src="./p1-bait.webp">

Provide <img class='inline superspeed'> [Superspeed] to get to the boss while jumping or dodging the shockwave from [Annihilating Orb]. Stand to the side of his hitbox in order to bait the [Champion Staff] closer and start cleaving it down. Do not stand between the boss and the arena wall: this can cause the staff to overlap completely with Vloxx's hitbox, which will cause him to walk away until they no longer overlap.

{: .warning}
The shockwave from [Annihilating Orb] can sometimes not be rendered if the player is close enough to Vloxx when he teleports. Always jump or dodge as if it was there.

{: .warning}
The [Champion Staff] is affected by movement-impairing conditions such as <img class='inline immobile'> [Immobile] and <img class='inline chilled'> [Chilled]. For this reason, groups should try to avoid applying conditions to it, including using skills such as <img class='inline epidemic'> [Epidemic], until it's positioned correctly and can be cleaved.

Healers can immediately target the staff once it's close, so they are ready to CC it when it reaches 25% HP. Have players walk away from it beforehand so that they do not prematurely pick up any <img class='inline ascension'> [Ascension].

{: .warning}
Only collect orbs if there is more than one stack of <img class='inline empowered'> [Empowered] on the boss. This is because orbs will only be generated when CCing a weapon if Vloxx has at least one <img class='inline empowered'> stack.

Players targeted by [Probability Distribution] (including the <img class='inline fixate-icon'> [Fixate]) can place it down between the boss and the wall of the arena, leaving some free space closer to the boss if possible. The <img class='inline fixate-icon'> [Fixate] should then stand opposite from the rest of the group, baiting [Eternal Reflection] away.

---

#### Second Sequence

```mermaid
flowchart LR
    %%{init: {'themeVariables': { 'edgeLabelBackground': 'transparent'}}}%%
    linkStyle default stroke:#7fdefd,stroke-width:3px,color:#7fdefd,font-size:13px,background-color:#000000
    classDef default fill:#000000,stroke:#7fdefd,color:#7fdefd

    greens("`<img class='medium greens'> Greens`")
    curse("`<img class='medium curse'> Surrounding Curse`")
    orb("`<img class='medium orb'> Annihilating Orb`")
    chains("`<img class='medium chains'> Chains`")

    chains --> orb
    orb --> greens
    greens --> curse
```

The <img class='inline fixate-icon'> [Fixate] should move on group before [chains] start spawning. As soon as the third green appears, healers can <img class='inline stunbreak'> [Stunbreak] using <img class='inline marshal'> [Tale of the Valiant Marshal]. Ensure that greens do not overlap and at least two people are present in each green.

{: .note}
Call out if <img class='inline stunbreak'> [Stunbreak] is not available beforehand: in this case, at least one person should follow each chained player to ensure that the green does not fail.

Immediately after the <img class='inline stunbreak'> [Stunbreak], the <img class='inline fixate-icon'> [Fixate] should position between Vloxx and the arena wall to bait [Annihilating Orb]; one person should follow them to satisfy the green. When done correctly, this ensures that the dash is interrupted by the arena wall, resulting in minimal movement and increased damage uptime. Healers should provide <img class='inline stability'> [Stability] for the dash and shockwave using <img class='inline crescendo'> [Crescendo].

After the dash, players should be ready to bait [Greens]. This should be the first time in the encounter that they need to be solved, but the <img class='inline fixate-icon'> [Fixate] should still be the person that started the fight, requiring less improvisation overall.

---

#### Third Sequence

```mermaid
flowchart LR
    %%{init: {'themeVariables': { 'edgeLabelBackground': 'transparent'}}}%%
    linkStyle default stroke:#7fdefd,stroke-width:3px,color:#7fdefd,font-size:13px,background-color:#000000
    classDef default fill:#000000,stroke:#7fdefd,color:#7fdefd

    greens("`<img class='medium greens'> Greens`")
    orb("`<img class='medium orb'> Annihilating Orb`")
    chains("`<img class='medium chains'> Chains`")
    pools("`<img class='medium pools'> Pools`")

    pools --> orb
    orb --> chains
    chains --> greens
```

Place the [pools] from [Probability Distribution] away from the group, towards the wall. This mechanic usually coincides with a new <img class='inline fixate-icon'> [Fixate], who should then position between the boss and <img class='inline arrow'> to bait the dash towards the [Champion Staff], as it will be respawning soon.

[Chains] and [Greens] are then solved the same as previously. Groups with high DPS should be phasing during this sequence.

If the phase continues further, you will get an additional cast of [Annihilating Orb], followed by [Surrounding Curse] and [Probability Distribution]. Solve these mechanics as with previous occurrences. Try to bait the dash towards <img class='inline arrow'> if possible. You should be phasing shortly after [Probability Distribution]: if this is not the case, you may have a DPS issue that will see you struggle with the enrage timer.

<img class=divider>

## First Split Phase

After phasing the boss to 70%, where you go depends on the state of the [Champion Staff].
- If the [Champion Staff] is low, CC it while running over to the [Champion Cosmic Piercer].
- If the [Champion Staff] is healthy, stack on it, DPS it down and wait for the elementals to teleport to you.

{: .note}
Players running <img class='inline epidemic'> [Epidemic] can use it on Vloxx once he becomes targetable. This will usually spread his conditions (which should persist from the previous phase) to all the adds in the arena. With enough <img class='inline scourge'> [Scourges], this can even kill all the elite elementals outright.

{: .warning}
When the staff is low, move away from it so as to not collect <img class='inline ascension'> [Ascension] prematurely. Only collect after the CC, since Vloxx gains 10 <img class='inline empowered'> stacks then.

CC the [Champion Cosmic Piercer] once you are DPSing it to prevent it from teleporting away. Provide <img class='inline stability'> [Stability] or <img class='inline aegis'> [Aegis] for the large AoE <img class='inline float'> [Floats] that Vloxx casts on the group during this phase.

Once all elementals are dead, move to Vloxx and stack on <img class='inline circle'> while CCing his <img class='inline defiance'> [Defiance Bar].

<img class=divider>

## Second Phase

In very high DPS groups that rapidly complete the split phase, [Judgement of Eternity] may not be off cooldown before the beginning of the second phase. This will mix up the precise order of mechanics, resulting in the boss dashing first before casting [Judgement of Eternity]. Most considerations in this section remain valid, but players will have to adapt to the new skill order.

---

#### Opening Sequence

```mermaid
flowchart LR
    %%{init: {'themeVariables': { 'edgeLabelBackground': 'transparent'}}}%%
    linkStyle default stroke:#7fdefd,stroke-width:3px,color:#7fdefd,font-size:13px,background-color:#000000
    classDef default fill:#000000,stroke:#7fdefd,color:#7fdefd

    greens("`<img class='medium greens'> Greens`")
    charge("`<img class='medium charge'> Charge`")
    pizza("`<img class='medium pizza'> Worldpiercer`")
    spears("`<img class='medium spears'> Raging Storm`")

    greens --> charge
    charge --> pizza
    pizza --> spears
```

Start the phase by baiting [Greens]. The <img class='inline fixate-icon'> [Fixate] should stack on <img class='inline circle'> to bait [Cosmic Charge] towards the staff spawn point on <img class='inline arrow'>. Once the indicator for the mechanic appears, move out of it while solving greens. Healers should provide:
- <img class='inline stability'> [Stability] with <img class='inline marshal'> [Tale of the Valiant Marshal] to prevent <img class='inline knockback'> [Knockback].
- <img class='inline aegis'> [Aegis] with <img class='inline rogue'> [Tale of the Honorable Rogue] to prevent the charge's boonstrip component from removing <img class='inline stability'> [Stability].

Follow the charge with the greens, stacking on top of the trail once they pop. Out-heal the damage from the trail, and have the <img class='inline fixate-icon'> [Fixate] position slightly to the side of the main stack, so that [Worldpiercer] spawns offset from the main group, reducing the amount of movement necessary.

<img class=center width='70%' src='./p2-opener.webp'>

{: .note}
This opener has the advantage of bringing the group towards the [Champion Staff] spawn (potentially collecting any <img class='inline ascension'> [Ascension] left over if the staff was killed in the split phase) and freeing up the way towards the center of the arena, which makes it much easier to gather any orbs dropped by the [Champion Spear].

Immediately after the charge, the group will deal with [Raging Storm]. If you have a solo bubble, use it now. If you have a [rotation](#projectile-management), you can time the three casts as follows.
1. The <img class='inline cpc'> first when the initial spear is about to land.
2. The <img class='inline cpc'> second when the boss uses [Thousand Strikes].
3. The <img class='inline cpc'> last when the indicators for [Probability Distribution] appear.

{: .note}
These timings are just indications of when to use the skill; you can also just count six seconds between casts. 

---

#### Second Sequence

```mermaid
flowchart LR
    %%{init: {'themeVariables': { 'edgeLabelBackground': 'transparent'}}}%%
    linkStyle default stroke:#7fdefd,stroke-width:3px,color:#7fdefd,font-size:13px,background-color:#000000
    classDef default fill:#000000,stroke:#7fdefd,color:#7fdefd

    greens("`<img class='medium greens'> Greens`")
    charge("`<img class='medium charge'> Charge`")
    pizza("`<img class='medium pizza'> Worldpiercer`")
    pools("`<img class='medium pools'> Pools`")

    pools --> pizza
    pizza --> greens
    greens --> charge
```

Play [Probability Distribution] by having the three targeted players run out behind the group and place the pools slightly to the side. This ensures that the group does not have to move from its current position.

<img class=center width='70%' src='./p2-pools-baiting.webp'>

Immediately after placing the pools, the <img class='inline fixate-icon'> [Fixate] should position to the side in order to bait [Worldpiercer] off the main group.

Bait greens immediately after [Worldpiercer]. The green positioning once targets are selected is similar for both *anchor* and *subgroup* baiting. In both cases, the <img class='inline fixate-icon'> [Fixate] will move behind the pools, leaving as much space as possible for the other greens to maneuver, while one green stays melee and the other goes ranged.

<img class=center width='70%' src='./p2-green-charge.webp'>

[Cosmic Charge] lines up almost perfectly with [Greens], and space is reduced due to [Worldpiercer] and the leftover pools from [Probability Distribution]. Healers should be prepared to provide <img class='inline stability'> [Stability] with <img class='inline marshal'> [Tale of the Valiant Marshal]. <img class='inline august-queen'> [Tale of the August Queen] can also be used to provide additional safety and protection from <img class='inline knockback'> [Knockbacks] and boonstrip.

{: .warning}
A new <img class='inline fixate-icon'> [Fixate] is often selected at this point: be ready for the charge to go in an unexpected direction.

Healers should then provide <img class='inline superspeed'> [Superspeed] with <img class='inline rogue'> [Tale of the Honorable Rogue] for moving to Vloxx's new location.

{: .warning}
Not highlighted in this guide are several casts of [Thousand Strikes] that occur during this and following sequences. These deal significant damage and apply multiple stacks of <img class='inline vuln'> [Vulnerability], and can be dangerous, especially if overlapping with casts from the [Champion Spear]. Healers should save their burst heals and time them with these attacks, then cleanse afterwards.

---

#### Third Sequence

```mermaid
flowchart LR
    %%{init: {'themeVariables': { 'edgeLabelBackground': 'transparent'}}}%%
    linkStyle default stroke:#7fdefd,stroke-width:3px,color:#7fdefd,font-size:13px,background-color:#000000
    classDef default fill:#000000,stroke:#7fdefd,color:#7fdefd

    greens("`<img class='medium greens'> Greens`")
    pizza("`<img class='medium pizza'> Worldpiercer`")
    spears("`<img class='medium spears'> Raging Storm`")
    pools("`<img class='medium pools'> Pools`")
    charge("`<img class='medium charge'> Charge`")

    spears --> pools
    pools --> pizza
    pizza --> greens
    greens --> charge
```

Run after the boss and move out of the trail. [Raging Storm] begins almost immediately: solve it the same as with the previous cast, by either setting up a solo bubble or cycling through the projectile negation rotation.

[Probability Distribution] and [Worldpiercer] heavily overlap during this sequence. Solve these two mechanics by:
1. Calling out a side to move to once [Worldpiercer] spawns on the group.
2. Stack [Probability Distribution] on the group, call out a side to dodge to and wait for it to drop.
3. Once the pools have dropped and the walls have spawned, all the group should dodge out of the AoEs and through the wall, ending up in a clear "slice".

<img class=center width='100%' src='./p2-pool-dodging.webp'>

Make sure to cleanse after dodging through the wall, as it will apply a dangerous amount of <img class='inline burning'> [Burning]. Shortly after, you will have to solve [Greens] followed by [Cosmic Charge]. Compared to earlier, there is almost no overlap between these two mechanics, making them much easier to solve.

If the phase continues further, the group will have to deal with an additional cast of [Raging Storm] followed by [Worldpiercer] and [Probability Distribution]. Solve these mechanics the same as with previous occurrences. You should be phasing amply before the next [Greens].

<img class=divider>

## Second Split Phase

Walls left over from [Worldpiercer] at the beginning of this phase are real, and will remain until they despawn naturally. Make sure to cleanse if your group has to dodge through any. Arrow indicators resulting from phasing before the skill finishes casting are not real, and cannot hurt you.

Similarly to the previous split phase, you can decide to either focus down the living [Champion Weapons] and let the elementals come to you (common in achievement runs), or concentrate on [Champion Elementals] to get a faster split phase overall. <img class='inline epidemic'> [Epidemic] should be used on Vloxx once he becomes targetable.

The elementals in this phase are more annoying than in the previous split: in particular the [Champion Bulwark] has a charge attack and a projectile attack that inflict <img class='inline knockback'> [Knockback] and strip boons. Try to provide <img class='inline stability'> [Stability] for the charge and <img class='inline feedback'> [Feedback] for the projectiles. <img class='inline cpc'> [Corrosive Poison Cloud] and other projectile blocks do not work with these attacks: full reflection is required.

<img class=divider>

## Third Phase

This phase is played in a more freeform manner, as it does not require much movement from the main stack. Its main focus is on *opposition tanking*, where the <img class='inline fixate-icon'> [Fixate] will stack on the opposite side of the boss from the main group, resulting in advantageous patterns for [Excision Extremis] and less damage and mechanics to deal with overall.

Pain points in this phase usually arise around <img class='inline fixate-icon'> [Fixation] changes:
- The first change happens immediately after the second set of [Greens], and usually leaves enough time to react and reposition.
- The second change happens two [Excision Extremis] casts after the second [Slice Through Reality] port, and is much more difficult to react to, often leading to <img class='inline invuln'> [Downstates].

---

#### Opening Sequence

```mermaid
flowchart LR
    %%{init: {'themeVariables': { 'edgeLabelBackground': 'transparent'}}}%%
    linkStyle default stroke:#7fdefd,stroke-width:3px,color:#7fdefd,font-size:13px,background-color:#000000
    classDef default fill:#000000,stroke:#7fdefd,color:#7fdefd

    greens("`<img class='medium greens'> Greens`")
    circle("`<img class='medium swords'> Echoing Blade`")
    port("`<img class='medium port'> Slice Through Reality`")
    geometry("`<img class='medium geometry'> Excision Extremis`")

    greens --> circle
    circle --> port
    port --> geometry
```
{: .center}

Begin the phase by playing [Greens] close to the boss. [Echoing Blade] will start casting halfway through this mechanic: use reflects to block the red sword projectiles, assigning one person to each green so that the entire squad is covered. Heal and time <img class='inline august-queen'> [Tale of the August Queen] to prevent <img class='inline invuln'> [Downstates], as anyone going down at this point will not be able to take the port thus remaining stranded from the rest of the group.

Immediately after the greens pop, the squad should stack inside Vloxx's hitbox to get ported by [Slice Through Reality]. Healers should use <img class='inline marshal'> [Tale of the Valiant Marshal] to provide <img class='inline stability'> [Stability] before the port, or <img class='inline stunbreak'> [Stunbreak] after.

Once out of the portal, the <img class='inline fixate-icon'> [Fixate] should immediately move to the outside of the boss's hitbox, towards the arena wall. Healers should provide <img class='inline superspeed'> [Superspeed] with <img class='inline rogue'> [Tale of the Honorable Rogue] to make it easier for them to move against the push effect from [Slice Through Reality]. The rest of the squad should stack on the opposite side of Vloxx's hitbox, towards the inside of the arena.

If this maneuver is done correctly, the boss will then cast [Excision Extremis] while facing *away* from the main group. This results in safe spots behind the boss, where the main group is already stacking.

<div markdown=block class=subtext>
Video: difference between [Excision Extremis] patterns when the target is in front of vs. behind the boss. This animation was generated using [Narokath's Excision Simulator](https://narokath.github.io/vloxx-guide/excision-simulator.html).
</div>

<video class='bordered center' width="80%" controls>
<source src='../videos/excision-single-target.mp4' type='video/mp4'>
</video>

If done too slowly, the boss will cast [Excision Extremis] on the group. Players should avoid the incoming damage by bursting heals, double dodging, or using mass invulnerability skills such as <img class='inline august-queen'> [Tale of the August Queen] if available.

---

#### Opposition Tanking

The phase continues using the positioning introduced in the previous section: the <img class='inline fixate-icon'> [Fixate] will stay on the outside of the boss, getting target healed by both defensive supports while baiting mechanics away from the main stack.

[Division Eternal] is the most dangerous attack for the <img class='inline fixate-icon'> [Fixate]: if they are too far from the boss, it will hit multiple times, often resulting in <img class='inline invuln'> [Downstates]. It can be dealt with in two manners:
1. If the attack overlaps with [Probability Distribution], you can evade it by dodging backwards when the boss completes his first spin. You then have a comfortable leeway to place the AoE against the arena wall.
2. If the attack does not overlap, you can walk forward into Vloxx's hitbox as soon as you see the animation, completely avoiding the AoE.

{: .note}
Non-fixated players targeted by [Probability Distribution] should not place it against the wall, instead walking to the side of the group. In general, avoid walking in front of the boss and taking unnecessary damage unless you are <img class='inline fixate-icon'> [Fixated].

Whenever [Echoing Blade] occurs, use <img class='inline cpc'> [Corrosive Poison Cloud] and <img class='inline feedback'> [Feedback] on both the <img class='inline fixate-icon'> [Fixate] and the main stack. Solve [Greens] by having the <img class='inline fixate-icon'> [Fixate] stay where he is and sending players (whether it be the healers or the center group, according to your strategy) to their green.

{: .legendary}
In Legendary Mode, the red swords from [Echoing Blade] cannot be blocked using projectile negation. Be aware that this skill will deal more damage compared to CM runs: players should be ready to dodge, sidestep incoming projectiles, and heal.

The next <img class='inline fixate-icon'> [Fixate] will usually be selected during [Echoing Blade], immediately after the second set of [Greens]. They should be ready to quickly change places with the previous <img class='inline fixate-icon'> [Fixate] in order to prevent [Division Eternal] from hitting the main stack.

Once this skill casts, the new <img class='inline fixate-icon'> [Fixate] should move through the boss's hitbox to the left side and bait the direction for [Slice Through Reality]. Healers should once more provide <img class='inline stability'> [Stability]/<img class='inline stunbreak'> [Stunbreak] and <img class='inline superspeed'> [Superspeed] to facilitate repositioning after the port.

{: .note}
>The reason for porting to the side instead of back to the center of the arena is so that players have a clear indicator of where they should be stacking: <img class='inline fixate-icon'> [Fixate] on the outside and everyone else on the inside. When porting to the center, this positioning can be unclear, leading to mistakes and <img class='inline invuln'> [Downstates].
>
> <img class=center width='80%' src='./p3-port-bait.webp'>
>
> Additionally, this prevents a bug where the boss teleports in place, which can lead to it gaining a large amount of <img class='inline empowered'> [Empowered].

If healers used <img class='inline august-queen'> [Tale of the August Queen] on the first [Greens] of the phase, it will be off-cooldown in time for the third greens, which can be useful as they overlap with a cast of [Excision Extremis].

Vloxx will change <img class='inline fixate-icon'> [Fixate] one more time, after the second cast of [Excision Extremis] following the second port. The timing for this change is tight enough that it often results in [Division Eternal] casting on the group. Players should be ready to dodge if this is the case, and healers should be prepared to out-heal and re-boon.

<img class=divider>

## Third Split Phase

Again in this phase you have the choice of whether to go after the [Champion Weapons] or [Champion Elementals]. Groups going for the achievement or with a lot of extra time should focus on the weapons, as it is beneficial to have them out of the way for the next phase (especially the [Champion Staff]!). Groups with little time left can instead focus the elementals for a faster overall split phase.

The elite [Bulwark] will once more use charges and projectiles throughout the split phase: deal with them the same as previously. Use <img class='inline epidemic'> [Epidemic] on the boss to kill the elites, and stack on <img class='inline triangle'> to CC.

<img class=divider>

## Final Phase

This phase can be played in two ways:
- *Melee* strategies are viable in CM only, and keep the squad in a static melee position while rotating projectile reflection.
- *Ranged* strategies are viable for both CM and LCM, and have the group rotate constantly around the boss to avoid mechanics.

---

#### Melee Strategy

This strategy takes advantage of the fact that Vloxx is facing *east* for the entirety of the phase. This means that players can stack due west (on the <img class='inline triangle'> marker) to avoid all casts of [Excision Extremis]. This requires permanent projectile reflection to manage [Raging Storm], but otherwise is fully melee and grants higher DPS than the ranged strategy.

Begin the phase by solving [Greens] close to the boss. The boss is <img class='inline invuln'> [Invulnerable] at this point, so use the time to pre-stack conditions and damage any [Champion Weapons] that are still alive. Once the greens pop, stack on <img class='inline triangle'> and get ready for the projectile rotation.
1. Use the first <img class='inline cpc'> [Corrosive Poison Cloud] when [Surrounding Curse] appears.
2. The second should be placed during [Excision Extremis].
3. The third should be placed when the circles from [Probability Distribution] are halfway full.

{: .note}
These timings are just indications of when to use the skill; you can also count six seconds between casts. 

All <img class='inline cpc'> [Corrosive Poison Cloud] casts should be on <img class='inline triangle'>. The <img class='inline scourge'> [Scourges] should recast the skill as soon as it comes off cooldown, prioritizing it over anything else.

{: .warning}
[Probability Distribution] should be placed behind the group. Players should wiggle to see if they are targeted by the mechanic: many failures at this point occur due to players not realizing they are targeted and placing an AoE on the safe spot.

Immediately after [Probability Distribution], players should bait greens. There are two ways to play the greens once they are baited.
- *Bunker* greens are played by having all three greens overlap inside the area of a single <img class='inline cpc'> [Corrosive Poison Cloud]. This ensures that players are covered 100% of the time, but requires very precise positioning.

<img class=center width='60%' src='./p4-bunker-greens.webp'>

- *Feedback* greens are played by having players position in the normal manner, and covering the side greens with <img class='inline feedback'> [Feedback]. <img class='inline august-queen'> [Tale of the August Queen] can also be used when the greens are three quarters of the way filled, since <img class='inline feedback'> [Feedback] only lasts 6 seconds.

<img class=center width='55%' src='./p4-standard-greens.webp'>

Once greens are solved, players can go back to stacking normally. The phase should end before the third greens occur, as they have a nasty overlap with every other mechanic present in the phase.

---

#### Ranged Strategy

This strategy is most useful for *Legendary Mode*, as it does not require any projectile reflection. It involves rotating around the boss, [Boneskinner](https://wiki.guildwars2.com/wiki/Boneskinner) style, avoiding mechanics by moving out of them.

Begin the phase by solving [Greens] close to the boss. The boss is <img class='inline invuln'> [Invulnerable] at this point, so use the time to pre-stack conditions and damage any [Champion Weapons] that are still alive. Once the greens pop, move out, stay ranged and start rotating, remaining stacked as much as possible. Only move once you see mechanics on you: if you move too much you run the risk of going "all the way around" and cutting off your own path.

You can solve [Probability Distribution] by letting the targeted players stay on stack and have everyone dodge to the side once the pools drop. Immediately after this mechanic you will have to bait [Greens]. These are usually solved by having one group stay melee, with the other greens lined up behind them.

Stack up after the greens and continue rotating. The phase should end before the third greens occur, as they have a nasty overlap with every other mechanic present in the phase.

<img class=divider>

[Return to Home](../index.html){: .btn} [Mechanical Reference](../mechanics/index.html){: .btn} [Return to Top](#strategy-guide){: .btn .fixed}
{: .center}

<!-- Links to other pages in the guide -->
[Judgement of Eternity]: ../mechanics/index.html#judgement-of-eternity
[Greens]: ../mechanics/index.html#judgement-of-eternity
[green]: ../mechanics/index.html#judgement-of-eternity
[Probability Distribution]: ../mechanics/index.html#probability-distribution
[pools]: ../mechanics/index.html#probability-distribution
[Visions of Eternity]: ../mechanics/index.html#visions-of-eternity
[Threshold of Eternity]: ../mechanics/index.html#threshold-of-eternity
[Annihilating Orb]: ../mechanics/index.html#annihilating-orb
[Ascension's Sacrifice]: ../mechanics/index.html#ascensions-sacrifice
[chains]: ../mechanics/index.html#ascensions-sacrifice
[Eternal Reflection]: ../mechanics/index.html#eternal-reflection
[Surrounding Curse]: ../mechanics/index.html#surrounding-curse
[Cosmic Charge]: ../mechanics/index.html#cosmic-charge
[Raging Storm]: ../mechanics/index.html#raging-storm
[Thousand Strikes]: ../mechanics/index.html#thousand-strikes
[Worldpiercer]: ../mechanics/index.html#worldpiercer
[Division Eternal]: ../mechanics/index.html#division-eternal
[Echoing Blade]: ../mechanics/index.html#echoing-blade
[Excision Extremis]: ../mechanics/index.html#excision-extremis
[Slice Through Reality]: ../mechanics/index.html#slice-through-reality

[Ascension]: ../mechanics/index.html#-ascension
[Empowered]: ../mechanics/index.html#-empowered
[Fixate]: ../mechanics/index.html#-fixate
[Fixated]: ../mechanics/index.html#-fixate
[Fixation]: ../mechanics/index.html#-fixate

[Phase 1]: #first-phase
[Staff Phase]: #first-phase
[Phase 2]: #second-phase
[Spear Phase]: #second-phase
[Phase 3]: #third-phase
[Sword Phase]: #third-phase
[Phase 4]: #final-phase
[Final Phase]: #final-phase

[markers]: #markers

<!-- Links to classes and specializations -->
[Vindicator]: https://wiki.guildwars2.com/wiki/Vindicator
[Necromancers]: https://wiki.guildwars2.com/wiki/Necromancer
[Troubadour]: https://wiki.guildwars2.com/wiki/Troubadour
[Evoker]: https://wiki.guildwars2.com/wiki/Evoker
[Luminary]: https://wiki.guildwars2.com/wiki/Luminary
[Amalgam]: https://wiki.guildwars2.com/wiki/Amalgam
[Specter]: https://wiki.guildwars2.com/wiki/Specter
[Scourge]: https://wiki.guildwars2.com/wiki/Scourge
[Scourges]: https://wiki.guildwars2.com/wiki/Scourge

<!-- Links to player skills -->
[Feedback]: https://wiki.guildwars2.com/wiki/Feedback
[Corrosive Poison Cloud]: https://wiki.guildwars2.com/wiki/Corrosive_Poison_Cloud
[We Will Never Yield!]: https://wiki.guildwars2.com/wiki/%22We_Will_Never_Yield!%22
[Tale of the Honorable Rogue]: https://wiki.guildwars2.com/wiki/Tale_of_the_Honorable_Rogue
[Tale of the Valiant Marshal]: https://wiki.guildwars2.com/wiki/Tale_of_the_Valiant_Marshal
[Tale of the August Queen]: https://wiki.guildwars2.com/wiki/Tale_of_the_August_Queen
[Epidemic]: https://wiki.guildwars2.com/wiki/Epidemic
[Crescendo]: https://wiki.guildwars2.com/wiki/Crescendo

<!-- Links to buffs and debuffs -->
[Downstating]: https://wiki.guildwars2.com/wiki/Downstate
[Downstates]: https://wiki.guildwars2.com/wiki/Downstate
[Downstate]: https://wiki.guildwars2.com/wiki/Downstate
[Invulnerable]: https://wiki.guildwars2.com/wiki/Invulnerability
[Invulnerability]: https://wiki.guildwars2.com/wiki/Invulnerability
[Vulnerability]: https://wiki.guildwars2.com/wiki/Vulnerability
[Might]: https://wiki.guildwars2.com/wiki/Might
[Resolution]: https://wiki.guildwars2.com/wiki/Resolution
[Protection]: https://wiki.guildwars2.com/wiki/Protection
[Stability]: ttps://wiki.guildwars2.com/wiki/Stability
[Float]: https://wiki.guildwars2.com/wiki/Float
[Floats]: https://wiki.guildwars2.com/wiki/Float
[Downstate]: https://wiki.guildwars2.com/wiki/Downstate
[Crippled]: https://wiki.guildwars2.com/wiki/Cripple
[Knockback]: https://wiki.guildwars2.com/wiki/Knockback
[Knockbacks]: https://wiki.guildwars2.com/wiki/Knockback
[Knockdown]: https://wiki.guildwars2.com/wiki/Knockdown
[Slow]: https://wiki.guildwars2.com/wiki/Slow
[Burning]: https://wiki.guildwars2.com/wiki/Burning
[Poison]: https://wiki.guildwars2.com/wiki/Poison
[Chilled]: https://wiki.guildwars2.com/wiki/Chilled
[Torment]: https://wiki.guildwars2.com/wiki/Torment
[Weakness]: https://wiki.guildwars2.com/wiki/Weakness
[Blinded]: https://wiki.guildwars2.com/wiki/Blinded
[Confusion]: https://wiki.guildwars2.com/wiki/Confusion
[Bleeding]: https://wiki.guildwars2.com/wiki/Bleeding
[Superspeed]: https://wiki.guildwars2.com/wiki/Superspeed
[Aegis]: https://wiki.guildwars2.com/wiki/Aegis
[Alacrity]: https://wiki.guildwars2.com/wiki/Alacrity
[Immobile]: https://wiki.guildwars2.com/wiki/Immobile

<!-- Links to enemies and enemy skills -->
[Champion Staff]: ../mechanics/index.html#weapons
[Champion Spear]: ../mechanics/index.html#weapons
[Champion Sword]: ../mechanics/index.html#weapons
[Champion Weapons]: ../mechanics/index.html#weapons
[Champion Elemental]: ../mechanics/index.html#elementals
[Champion Elementals]: ../mechanics/index.html#elementals
[Champion Cosmic Piercer]: ../mechanics/index.html#elementals
[Champion Bulwark]: ../mechanics/index.html#elementals
[Elite Elementals]: ../mechanics/index.html#elementals
[Bulwark]: ../mechanics/index.html#elementals

<!-- Other -->
[Defiance Bar]: https://wiki.guildwars2.com/wiki/Defiance_bar
[Stunbreak]: https://wiki.guildwars2.com/wiki/Stun_break
[Trailblazer]: https://wiki.guildwars2.com/wiki/Trailblazer's
[Celestial]: https://wiki.guildwars2.com/wiki/Celestial