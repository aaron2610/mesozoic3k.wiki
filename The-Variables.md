## Settlements
* set_buildings = 1 to 10
* bool settlementKeep;
* if setbuildings >= 9 then settlementKeep = true
* set_food_min = (clan_pop/1.5)+2


## Clan Math
* clan_pop = set_buildings x random(1 to 5)
* Each instance of pop is assigned a clan_member_id
* `if clan_member_id == 0, then clan_skill_bonus = 30 else`
* `clan_skill_bonus = cos(clan_member_id)*(1+2/clan_member_id)+(1+(1.25*clan_member_id))`
* `if clan_member_id == 0, then clan_job == "Leader" `

## Clan Varaibles
* int clan_pop
* int clan_member_id
* string clan_job
* float distFromClan = distance from settlementA to settlementB
* string clanBelief
* clanDiplomacy = (first check to see if the other has an opinion) THEN
* clanDipScore = sin(distFromClan*4)/(distFromClan/2)*5
* ` if clanBelief == other.clanBelief  them clanDipScore + 2


## Character Variables

* string charName
* bool hasNickname
* float hasNicknameChance
* `hasNicknameChance = Random.range(1,6)`

`if (hasNicknameChance <= 2)`

`hasNickname = false;`

`else `

public string charNickName
public string charFrom
* Display Name: charName + " of " + charFrom;
public float charStr = 50 + clan_skill_bonus
* float charStamina = 20 + clan_skill_bonus
* float charFootSpeed = Random.range(.9, 1.2)
* float charTotalDMG = (charStr / 10 ) + weaponDMG


https://graphsketch.com/sin(x)


[Graph of Pop](https://graphsketch.com/?eqn1_color=1&eqn1_eqn=sin(2%2Bx)*(1.1*x)&eqn2_color=2&eqn2_eqn=cos(x)*(1%2B2%2Fx)%2B(1%2B(1.25*x))&eqn3_color=3&eqn3_eqn=&eqn4_color=4&eqn4_eqn=&eqn5_color=5&eqn5_eqn=(x%2F1.5)%2B2&eqn6_color=6&eqn6_eqn=&x_min=0&x_max=25&y_min=-25&y_max=25&x_tick=1&y_tick=1&x_label_freq=5&y_label_freq=5&do_grid=0&do_grid=1&bold_labeled_lines=0&bold_labeled_lines=1&line_width=4&image_w=850&image_h=525)