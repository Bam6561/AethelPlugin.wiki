<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/AethelPlugin/wiki/"> Home </a></p>

<!-- TABLE OF CONTENTS -->
<details open>
  <summary><b> Table of Contents </b></summary>
  <ol>
    <li><a href="#attributes"> Attributes </a></li>
    <li><a href="#contributing"> Contributing </a></li>
  </ol>
</details>

<!-- ATTRIBUTES -->
## Attributes
Custom and modified attributes are displayed below.

| Attribute | Description |
|:----------|:------------|
| Max Health | Adds max health without visually displaying additional heart containers. |
| Critical Chance | Chance to deal critical damage. |
| Critical Damage | Critical damage multiplier. |
| Feint | Reduces target's counter chance. | 
| Accuracy | Reduces target's dodge chance. |
| Counter Chance | Chance to deal counter attacks. The number of counter attacks dealt is based on the defender's attack speed, at least 1, with the attack speed's whole number rounded down. The damage dealt per counterattack is based on the defender's attack damage, with no chance to deal critical damage. If the attacker dies from counter attacks, no damage is dealt to the defender. |
| Dodge Chance | Chance to ignore damage from attacking entities or explosions. |
| Armor Toughness | Flat damage mitigation from non-magical and non-environmental sources. Flat damage blocked is based on armor toughness divided by 2. If the damage blocked is higher than the incoming damage, then no damage is dealt to the defender. |
| Armor | Percent damage mitigation from non-magical and non-environmental sources. Each point of armor mitigates incoming damage by 2%, to a maximum of 40%. |
| Item Damage | Item ability damage modifier. |
| Item Cooldown | Item ability cooldown modifier. |
| Tenacity | Reduces the duration of negative statuses. |

<!-- CONTRIBUTING -->
## Contributing
1. Add the [enumeration](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/enums/rpg/AethelAttribute.java).

2. Display the attribute on the [Character Sheet](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/commands/character/SheetMenu.java).

3. Implement the attribute's functionality.

4. Document the details.
> * Add the new entry to this wiki page.

<p align="right"><a href="#top"> Back to Top </a></p>

<p align="center"><a href="https://github.com/Bam6561/AethelPlugin/wiki/"> Home </a></p>