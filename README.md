# Analyzing the Effect of Turn Order on Liar’s Dice under Complex Player Behavior

## Overview

This project analyzes the effect of player turn order in the game liar’s dice under non-random player behavior.

Liar's dice is a game where players secretly roll dice and make bids on the total number of dice in play, both the known ones in a player's hand and
those concealed in other players' hands. Bidding increases until a player challenges the previous bid by calling 'liar.' All players reveal the dice
they rolled, and if the current bid is not in play, the previous player loses the round; if those dice are in play, the player who made the challenge
loses the round.

[Previous work by Lin & Liang](https://github.com/Yena830/Liars_dice_IS597PR) showed that player order had a strong effect on win probabilities.
Their First Caller Advantage experiment found that in a five-player game, the person to go last in the round actually has the greatest advantage,
with the first player generally placing second overall. However, this experiment was only tested using random player behavior, not with the more
advanced strategies (Preferred Dice Bid, Optimal Challenge Threshold, Conservative Bid Increase, etc.) developed later in that project. As such,
it remains unclear whether this advantage is inherent in the game itself, or a result of the specific implementation of random behaviors the team
employed. This
project seeks to refine and expand upon those strategies and reanalyze the effect of player position with more complex, human-like player behaviors.

**Contents**
<!-- TOC -->
* [Analyzing the Effect of Turn Order on Liar’s Dice under Complex Player Behavior](#analyzing-the-effect-of-turn-order-on-liars-dice-under-complex-player-behavior)
  * [Overview](#overview)
  * [Gameplay](#gameplay)
    * [Game Variations](#game-variations)
    * [Test Strategies](#test-strategies)
  * [Validation](#validation)
    * [V1. Dice Rolls](#v1-dice-rolls)
    * [V2. Turn Order Advantage](#v2-turn-order-advantage)
      * [Loss Penalty: Player Elimination](#loss-penalty-player-elimination)
      * [Loss Penalty: Lost Die](#loss-penalty-lost-die)
      * [Control: Random Behaviors, Random Turn Order](#control-random-behaviors-random-turn-order)
  * [Player Strategies](#player-strategies)
    * [S1. Logical Bidding](#s1-logical-bidding)
    * [S2. Challenge Threshold](#s2-challenge-threshold)
      * [Random Bidding](#random-bidding)
      * [Logical Bidding](#logical-bidding)
    * [S3. Preemptive Challenging](#s3-preemptive-challenging)
      * [Optimal Challenge Threshold](#optimal-challenge-threshold)
      * [Suboptimal Challenge Threshold](#suboptimal-challenge-threshold)
    * [S4. Situational Aggression](#s4-situational-aggression)
  * [Revisiting Turn Order Advantage](#revisiting-turn-order-advantage)
  * [Game Variation: Losing Player Bids First](#game-variation-losing-player-bids-first)
    * [Complex Player Strategies with Variant Game Rule](#complex-player-strategies-with-variant-game-rule)
  * [Conclusion](#conclusion)
  * [Limitations](#limitations)
  * [References](#references)
<!-- TOC -->

![Dice rolling graphic](/Graphics/Dice_header.png)
Photo by [Robert Stump](https://unsplash.com/@stumpie10?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText)
on [Unsplash](https://unsplash.com/photos/red-and-white-dice-lot-pQyTChJwEDI?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText")

## Gameplay

1. **Roll:** All players secretly roll dice, with each player only looking at their own hand of dice.
2. **Opening bid:** The first player makes a bid on how many of a particular die face they believe are in play among all players' hands.
	- "I believe there are seven 4s."
3. **Bidding continues:** Subsequent players may make a new bid, but must increase the die face, the die quantity, or both. If increasing the
   quantity of a bid, the player may bid for any die face, but the quantity can never decrease.
	- "There are seven 5s."
	- "Nine 4s."
	- "Ten 1s."
4. **Challenge:** Instead of making a new bid, a player can instead challenge the previous player by calling "Liar!"
5. **Reveal dice:** Players total up the number of dice in play and validate the challenge. The challenge fails if there are at least as many of
   the chosen face in play as the challenged bid; the challenge succeeds if the challenged bid is higher than what's in play. The player that lost
   the challenge is out of the game.
6. **New round begins:** Players reroll their dice and begin a new round. Play continues until only one player remains.

### Game Variations

- **Alternate Loss Penalty:** Instead of a player being immediately eliminated from the game when they lose a challenge, they may instead lose one
  die but continue to play as long as they have dice to roll. This rule variation is necessary for some play strategies, and will be used after the
  validating the
  model replicates the original project results.
- **Losing Player Bids First:** If a player loses a challenge, they make the first bid of the next round. This game variation will be explored later
  in the project.

### Test Strategies

- **Logical Bidding:** Players prefer to make bids on the die face in their hand they have the most of, and increase the bid quantity by the lowest
  amount possible.
- **Optimal Challenge Threshold:** Players challenge a bid once the bid quantity is over a set percentage of the dice in play. Tests for different
  challenge thresholds are required to find an optimal threshold value.
- **Preemptive Challenging:** If a player is about to make a bid that they themselves would challenge, it may prove advantageous to challenge the
  previous player instead of making a risky bid themselves.
- **Situational Aggression:** Playing more aggressively or defensively as players lose dice may help take advantage of the unequal knowledge of the
  game state. Players with more dice than their opponent can risk higher bids, and players with fewer dice could play more safely to avoid unsafe
  challenges.

## Validation

For the model to be valid, it must reproduce certain expected behavior. These behaviors include random dice rolls, random player win rates when turn
order and play strategies are randomized, and evidence for a turn order advantage when turn order is not randomized.

### V1. Dice Rolls

The die roll distribution should be uniform, with each die face accounting for approximately 1/6 (16.67%) of the dice rolled.

![Bar chart of die face occurrence rates. Each face accounts for around 16.67% of the 280,000 rolls.](/Graphics/Die_rolls.png)

### V2. Turn Order Advantage

Using random player strategies, this repository reproduces the turn order advantage observed by Lin & Liang, with players that take their turn later
in the round tending to win more frequently.

Players take their turns in alphabetical order, starting with Alice and ending with Eve. Other simulations later in this notebook will randomize the
turn order for each game; player names will remain the same for the sake of consistency, but do not imply a set turn order.

#### Loss Penalty: Player Elimination

The original project used player elimination as its loss penalty, kicking players out of the game as soon as they lost a challenge. Under these
conditions, the current script shows a similar stratification of player win rates.

![Line graph showing stratification of win rates by player turn order, with the final player winning 47.17% of games.](/Graphics/Player_elimination.png)

#### Loss Penalty: Lost Die

When players instead lose a die upon losing a challenge, the stratification is even more pronounced, with the final player winning over 80% of games.

![Line graph of player win rates. The final player now wins 84.82% of games.](/Graphics/Lost_die.png)

This loss condition is much more permissive of the occasional misplay than player elimination. Player elimination likely has a leveling effect on win
rates, harshly punishing any mistake a player makes and setting a limit for how much of an advantage turn order can provide.

Some player strategies developed later in this notebook are incompatible with the player elimination loss condition. Since both loss conditions
exhibit a strong advantage to player order, all tests from this point forward will use the lost die penalty.

#### Control: Random Behaviors, Random Turn Order

With the strong advantage of turn order established, further analyses will randomize the turn order each game so as not to skew results when testing
different play strategies. With random strategies and randomized turn order, player win rates converge around 20%, as expected.

From this point forward, players no longer take their turns in alphabetical order.

![Line graph of win rates with randomized turn order. All players win around 20% of games.](/Graphics/Randomized_control.png)

## Player Strategies

### S1. Logical Bidding

Lin & Liang established that players that bid using the die face of which they have the most win more often than players that bid at random, as do
players that only increase the bid quantity by a single die. This project combines those behaviors into a single strategy, called logical bidding.

Throughout this notebook, Alice will always be the player used to test new play strategies. As expected, Alice wins considerably more often using
logical bidding than her opponents.

![Line graph of win rates. Alice wins 73.8% of games, with other players each winning around 6%.](/Graphics/Logical_bidding.png)

As play strategies are confirmed to be advantageous, they will generally be used later by all players when testing new strategies to ensure that
different strategies do not conflict with each other.

### S2. Challenge Threshold

Challenge thresholds represent the number of dice of a given face that a player is willing to believe are in other players' hands before challenging.
E.g., a challenge threshold of 60% means a player is willing to believe that 60% of the unknown dice in play are a given face, so a bid won't be
challenged if it is below 60% of the unknown dice in play. Higher threshold values result in fewer challenges made by that player.

Challenge thresholds will be tested in 5% increments, as in a five-player game, there are 20 unknown dice in play for each person, so a 5% change in
challenge threshold represents believing one more die in play.

Players that make challenges when a bid is over a certain threshold reliably win more often than players that challenge at random. However, the
optimal threshold at which to challenge is often dependent on the other strategies players employ.

#### Random Bidding

When players bid at random (without using logical bidding), win rates for the test player are consistently higher than the 20% observed for random
behavior, but show little variation at different challenge thresholds. It is difficult to call any particular challenge threshold the "optimal" one,
with all tested thresholds generally producing win rates between 25-35%.

![Stem graph of win rates at different challenge thresholds.](/Graphics/Optimal_threshold_random.png)

#### Logical Bidding

When players use the logical bidding strategy, win rates rise dramatically, and vary considerably more at different challenge thresholds. The
optimal challenge threshold here is around 70%, producing an 85% win rate, although all values above ~35% produce similar results.

![Stem graph of win rates at different challenge thresholds. Win rate rises sharply from around 15-25% before leveling off.](/Graphics/Optimal_threshold_logical.png)

### S3. Preemptive Challenging

If a player has decided not to challenge a previous bid, they may be forced to make a bid that they themselves would not believe. The preemptive
challenge strategy causes them to challenge rather than risk making an unsafe bid in this circumstance.

#### Optimal Challenge Threshold

As before, the effectiveness of this strategy is highly dependent on the other play strategies being employed. When playing with the optimized
challenge threshold from the previous experiment, preemptively challenging opponents is a significant detriment.

![Line graph of win rates. Alice wins 5.45% of games, with other players each winning around 23%.](/Graphics/Preemptive_challenge_optimal.png)

#### Suboptimal Challenge Threshold

However, when playing against a suboptimal challenge threshold, preemptive challenge is a considerable advantage.

![Line graph of win rates. Alice wins 29.15% of games, with other players each winning around 17%.](/Graphics/Preemptive_challenge_suboptimal.png)

Note: The choice of 17% as a suboptimal challenge threshold is used here, as it represents a belief that dice are rolled with perfect numerical
distribution, with each die face accounting for 1/6 of the dice in play.

### S4. Situational Aggression

As the game progresses, players lose dice at different rates, leading to unequal knowledge of the game state. In these cases, situational
aggression has two effects, depending on whether the current player has a hand size advantage or disadvantage against an opponent. When the current
player has fewer dice than their opponent, they are less willing to challenge bids made by that player so as not to lose even more dice. When at a
hand size advantage, situational aggression makes a player more likely to challenge in hopes of knocking their opponent out of the game entirely.

Although not included in this notebook, further testing of this condition was conducted with various combinations of other strategies. Situational
aggression never conferred any significant advantage, and was often slightly detrimental.

![Line graph of win rates. Alice wins 21.95% of games, with other players each winning 18-20%.](/Graphics/Situational_aggression.png)

## Revisiting Turn Order Advantage

With more complex play strategies now developed, the question of turn order advantage can be retested under more complex player behavior.
All
players will
employ all developed strategies.

![Line graph of win rates. Players are clustered around 20%, although still showing some stratifcation.](/Graphics/Turn_order_advantage.png)

Tested with these strategies, the advantage provided by turn order shrunk drastically. The variation in win rates between players is now around
14%, down from some 80% in the initial random trials, both using the lost dice challenge penalty. The win rate distribution has also mostly inverted,
with
players who take their turns earlier in the round winning more frequently.

## Game Variation: Losing Player Bids First

Although this project has shown that complex play strategies strongly reduce the effect of player turn order on win rates, an alternative game rule
has an even greater leveling effect. In this variation, after a challenge is made, the player that lost the challenge begins the next round,
instead of always resetting to the first player in the game.

With this game variation, even with all players using random strategies, the variation in win rate is reduced to around 4%.

![Line graph of win rates. Players are tightly clustered around 20%, showing very little stratifcation.](/Graphics/Game_variation_random.png)

### Complex Player Strategies with Variant Game Rule

And when the previously developed complex player strategies are used in this game variant, the effect of turn order disappears entirely.

![Line graph of win rates. Players are all but even around 20%, showing no clear stratifcation.](/Graphics/Game_variation_complex.png)

## Conclusion

These findings suggest that the advantage offered by turn order is not inherent in the game itself, but largely an artifact of random player behavior
and the game rules around which player begins the new round after a challenge. Having the player that lost the challenge begin the new round all but
negates turn-order advantage, and the use of complex player strategies eliminates that advantage entirely.

## Limitations

While the complex strategies developed in this project are shown to help reduce the effect of turn order, those strategies do not necessarily reflect
the strategies employed by real players in actual gameplay. The normally core game elements of bluffing and deception also cannot be readily
replicated by
strict, algorithmic processes. As such, it is debatable whether these findings can be extrapolated to real-world scenarios.

## References

- Lin, Y., & Liang, J. (2024). Liars_dice_IS597PR. GitHub. https://github.com/Yena830/Liars_dice_IS597PR

- Mehta, L. (2024, July 29). Annotating the end of lines using Python and Matplotlib. GeeksforGeeks.
  https://www.geeksforgeeks.org/data-visualization/annotating-the-end-of-lines-using-python-and-matplotlib/

- venkateshk1220. (2025a). Sort python dictionary by value. GeeksforGeeks. https://www.geeksforgeeks.org/python/sort-python-dictionary-by-value/ 