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
Statuses are like potion effects, except that statuses are measured in stacks that have individual durations.

Cumulative: Stacks are represented together.
| Cumulative Status | Description |
|:------------------|:------------|
| Batter | Reduces effective armor toughness. 1:1 |
| Bleed | Damage over time. 1:0.2 |
| Chill | Can be triggered by Shatter to deal an instance of damage. 1:0.5 |
| Electrocute | Damage over time that spreads its remaining stacks to nearby entities upon death. 1:0.2 |
| Soak | Allows and increases chain damage between entities. 1:2% |

Highest Instance: Stacks are represented by their highest stack application.
| Highest Instance Status | Description |
|:------------------------|:------------|
| Brittle | Reduces effective armor. 1:1 |
| Vulnerable | Increases damage taken. 1:2.5% |

<!-- CONTRIBUTING -->
## Contributing
1. Add the [enumeration](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/enums/rpg/StatusType.java).

2. Implement the status's functionality.

3. Document the details.
> * Add the new entry to this wiki page.

<p align="right"><a href="#top"> Back to Top </a></p>

<p align="center"><a href="https://github.com/Bam6561/AethelPlugin/wiki/"> Home </a></p>