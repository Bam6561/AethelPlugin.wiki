<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/AethelPlugin/wiki/"> Home </a></p>

<!-- TABLE OF CONTENTS -->
<details open>
  <summary><b> Table of Contents </b></summary>
  <ol>
    <li><a href="#abilities"> Abilities </a></li>
    <li><a href="#contributing"> Contributing </a></li>
  </ol>
</details>

<!-- ATTRIBUTES -->
## Abilities
Abilities are obtained from wearing equipment. There are two types of abilities: Passive and Active.

Passive abilities are automatically enabled, while active abilities must be bound through the character sheet menu settings first before being able to be used. To activate an active ability, select the hot bar slot the ability slot is bound to and crouch.

| Passive Trigger Types | Description |
|:----------------------|:------------|
| Below Health | Activated when below certain % of health. |
| Damage Dealt | Activated on damage dealt. The attack must be at least 75% charged to activate damage dealt passive abilities. |
| Damage Taken | Activated when taking damage. |
| On Kill | Activated on killing any living entity. |

| Passive Abilities | Description | Sub Types |
|:------------------|:------------|:----------|
| Buff | Applies a buff. | |
| Chain Damage | Deals chain damage. | Spark: Attacks chain to entities with soaked status. |
| Stack Instance | Applies stacks of Statuses. | Bleed, Brittle, Electrocute, Fracture, Soaked, Vulnerable |
| Potion Effect | Applies potion effects. | |

| Active Abilities | Description | Sub Types |
|:-----------------|:------------|:----------|
| Buff | Applies a buff. | |
| Clear Status | Causes statuses to be removed. | Dismiss: Clears all non-damaging potion effects and statuses. - Disregard: Clears all damaging potion effects and statuses. |
| Distance Damage | Causes damage at a distance. | Explode: Spherical shaped attack. - Force Sweep: Forward facing triangular arc shaped attack. - Force Wave: Omnidirectional forward-facing line-shaped attack. - Quake: Circular shaped attack. |
| Movement | Causes movement with velocity. | Dash: Forward facing movement. - Leap: Omnidirectional forward-facing angular movement. - Spring: Upwards facing movement. - Withdraw: Backwards facing movement. |
| Potion Effect | Applies a potion effect. | |
| Shatter | Immediately consumes all stacks of Brittle from nearby enemies to deal an instance of damage. | |
| Teleport | Causes instant movement. |  Blink: Omnidirectional forward-facing teleport. - Projection: Omnidirectional forward facing teleport that after a delay, teleports the user back to their original location. |

**Note:** 
- Movement-type abilities scale with ability user speed.
- Teleport-type abilities cannot go through bedrock or barrier.

<!-- CONTRIBUTING -->
## Contributing
1. Add the enumeration as either a [Passive Ability](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/enums/rpg/abilities/PassiveAbilityType.java) or [Active Ability](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/enums/rpg/abilities/ActiveAbilityType.java).

2. Implement the [Passive Ability](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/rpg/abilities/PassiveAbility.java) or [Active Ability](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/rpg/abilities/ActiveAbility.java)'s functionality.

3. Add the [Passive Ability](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/utils/abilities/PassiveAbilityInput.java) or [Active Ability](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/utils/abilities/ActiveAbilityInput.java)'s input data.

4. Document the details.
> * Add the new entry to this wiki page.

<p align="right"><a href="#top"> Back to Top </a></p>

<p align="center"><a href="https://github.com/Bam6561/AethelDataPackS3.5/wiki/"> Home </a></p>