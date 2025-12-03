# Description

This project implements a basic digital recreation of the cooperative card game ["The Mind"](https://cdn.1j1ju.com/medias/4c/1e/25-the-mind-rulebook.pdf), where players must collectively place cards in ascending order without communicating. The game logic focuses on simulating the original rules: shared progression through rounds, unique card distribution, and strict validation of card placement. 

Players receive a hand of unique cards drawn from a 1–100 deck. They must play their cards one by one to a common stack, ensuring that the sequence remains strictly ascending. If a player plays a card that is higher than a card still held by any other player, the game ends in a loss. Clearing all cards results in a victory and advancement to the next round.

**The system supports:**

* Player setup

* Card dealing

* Round progression

* Move validation

* Win/Loss conditions

## Features

* Full ruleset implementation for The Mind’s core mechanics.

* Configurable player count (up to 10).

* Unique deck handling:

  * A shuffled deck of cards numbered 1 to 100 with no duplicates.

  * Each round deals 5 + round cards per player.

* Sequential rounds from Round 0 up to Round 5.

* Shared play stack used by all players.

* Real-time play freedom: Any player can act at any moment; turn order is not enforced.

* Strict misplay detection: If a card is played higher than any unplayed card in another player’s hand, the game ends.

* Victory tracking: Completing all plays advances to the next round (or ends the game at the final round).

_**(Optional/if time permits)**_

> 1. Visual interface or multiplayer connectivity.

> 2. Animation/timing representation similar to the original game.

## How It Works

1. Game Setup

* Select number of players (max 10).

* Shuffle a 1–100 deck.

* Determine the current round (starting at 0).

2. Card Distribution

* Each player receives 5 + round cards.

* Cards are sorted within each hand for convenience, but players cannot share their information.

3. Gameplay

* An empty stack is created.

* Players can attempt to play a card at any time.

* When a card is played:

  * It must be higher than the current top of the stack.

  * It must not violate the rule that another player holds a lower card.If it does, the game ends _**(loss)**_.

  * If all cards from all players are successfully played. The round is cleared **_(victory)_**.

4. Round Progression

* After a win, the next round begins with increased hand size.

## Sources
https://www.meeplemountain.com/reviews/the-mind/