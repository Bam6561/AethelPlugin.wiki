<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/AethelPlugin/wiki/"> Home </a></p>

<!-- TABLE OF CONTENTS -->
<details open>
  <summary><b> Table of Contents </b></summary>
  <ol>
    <li><a href="#statuses"> Statuses </a></li>
    <li><a href="#contributing"> Contributing </a></li>
  </ol>
</details>

<!-- STATUSES -->
## Statuses
Statuses are like potion effects, except that statuses are measured in stacks that have individual durations. There are two types of statuses: cumulative and highest instance.

Cumulative: Stacks are represented together.
| Cumulative Status | Description |
|:------------------|:------------|
| Bleed | Damage over time. |
| Brittle | Can be triggered by Shatter to deal an instance of damage. |
| Electrocute | Damage over time that spreads its remaining stacks to nearby entities upon death. |
| Soaked | Allows and increases chain damage between entities. |

Highest Instance: Stacks are represented by their highest stack application.
| Highest Instance Status | Description |
|:------------------------|:------------|
| Fracture | Reduces an entity's effective armor value in damage calculations by 1 per stack. |
| Vulnerable | Increases damage taken by the entity by 2.5% per stack. |

<!-- CONTRIBUTING -->
## Contributing
1. Add the [enumeration](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/enums/rpg/StatusType.java).

2. Implement the attribute's functionality.

3. Document the details.
> * Add the new entry to this wiki page.

<p align="right"><a href="#top"> Back to Top </a></p>

<p align="center"><a href="https://github.com/Bam6561/AethelPlugin/wiki/"> Home </a></p>