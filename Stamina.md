Stamina is a new bar that activates when the player is using a Knights and Heraldry weapon or wearing knights and heraldry armour or both.

The player regenerates 1 stamina every second and, like health and hunger, there is 20 stamina. Stamina is also tied to hunger, when is reduced, stamina regeneration gets slower. If the player’s stamina is at 6 Stamina (3 Bolts) then all attacks will become sluggish/slower.

0 Stamina will cause the player to be unable to perform blocks or attacks nor would they be able to sprint, but they can still move with slowness 2.

Actions and consequences that reduce stamina:
- Attacking. Costs `0.01 * totalArmorWeight` Stamina
- Blocking. Costs `0.01 * totalArmorWeight` Stamina.
- On Block. Costs `0.03 * totalArmorWeight` Stamina.
- On Parry. Costs `0.025 * totalArmorWeight` Stamina.
- Sprinting. Costs `0.04 * totalArmorWeight` Stamina a second.
- Jumping. Costs `0.02 * totalArmorWeight` Stamina.
- Staying in water. Costs `0.02 * totalArmorWeight` Stamina every 2 seconds.