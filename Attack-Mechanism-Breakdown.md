### Checking Player's Offense Capability
- When PlayerA (the attacker) initiates an attack on PlayerB (the defender), the game first checks if PlayerA has any offensive capability.
- If PlayerA's offense score is zero, the attack fails immediately. This check ensures that a player must have some offensive units or strength to carry out an attack.

### Calculating Level Difference
- The game calculates the difference in levels between PlayerA and PlayerB.
- This level difference is used later in the calculations to determine factors like the amount of gold that can be plundered and the experience points gained.

### Determining Gold Plundered per Turn
- The base rate for gold plundering is set at 80% per turn.
- This rate is then adjusted based on the level difference between the two players. For example:
   - If the level difference is 0, the final GoldPerTurn rate is 80% * 5% = 4%.
   - If the level difference is 1, it becomes 80% * 15% = 12%, and so on.

### Simulating the Battle and Calculating Casualties

#### a. Initialization and Setup
- The battle is restricted to a certain number of turns, ranging from 1 to 10.
- The defender's fortifications play a crucial role, with their current hitpoints influencing the battle's dynamics.

#### b. Turn-by-Turn Simulation
- For each turn of the battle:
  - The defender's fortification provides a defense boost, calculated based on its remaining hitpoints and its inherent defense bonus percentage.
  - The killing strength (KS) and defense strength (DS) of both the attacker and defender are computed. These values are determined by the types and quantities of units and weapons each player possesses.
  - The offensive and defensive ratios are calculated. These ratios compare the attacker's killing strength to the defender's defense strength and vice versa.

#### c. Population and Unit Factors
- The target population (defender's defense units and possibly citizens) and the attacker's offense units are identified.
- The amplification factor is calculated based on the defender's population, adjusting the impact of the battle based on population size.
- The unit factors for both offense and defense are computed, providing a multiplier effect based on the relative number of units on each side.

#### d. Casualty Calculation
- Casualties for both sides are calculated using the offense-to-defense ratio, population, amplification factor, and unit factor. These casualties represent the number of units lost in the battle.
- If the defender has fortifications, their impact on casualties is considered. If fortifications are breached (hitpoints reduced to zero), this affects the casualty rate.
- The casualties are then distributed among the respective units of each player. If all defense units are defeated, additional casualties may be inflicted on the civilian population.

#### e. Fortification Damage
- The fortifications are targeted first in the battle. The amount of damage they sustain depends on the offense-to-defense ratio and the calculated casualties.
- If the fortifications are destroyed, their protective effect is lost, which can influence subsequent turns of the battle.

#### f. Experience Calculation
- Experience points are calculated for both the attacker and defender based on the battle's outcome and various factors like the offense-to-defense ratio and unit ratios.

#### g. Battle Conclusion
- The battle ends when either the maximum number of turns is reached or one side has no offense units left.
- The battle's results, including the remaining fort hitpoints, the number of turns taken, and the experience gained, are compiled.

#### h. Post-Battle Updates
- The players' models are updated with the new experience points and the state of their units post-battle.

### Experience and Gold Rewards
- After the battle, experience points are distributed to both players based on the battle outcome, the ratio of offense to defense, and the level difference.
- The attacker has the chance to plunder gold from the defender, calculated based on the number of turns the battle lasted and the adjusted GoldPerTurn rate.
- Additional experience points are awarded based on factors like the level difference between the players and whether the defender's fortifications were destroyed.

### Battle Outcome and Aftermath
- The game updates the statistics of both players after the battle, including their gold reserves, experience points, and the state of their units and fortifications.
- A detailed log of the battle is created, capturing various statistics and the outcome.
