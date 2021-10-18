## Makao rules
Rules of Makao differ wildly between groups of players, because of which this project had to pick one set of rules for all of the bots to follow. These are coded into the game mechanism and probably will not be changed.
### Game setup
There are four players. Every player is dealt five cards. A non-functional card from the deck is placed face-up as the first card of the stack. Random player starts.
### What can be placed on stack
To place a card on the stack, thrown card must match the top card of the stack. Matching means the two cards have the same suit or rank.

If a functional card was the last thrown, it may have an effect on what you are able to throw on the stack. Drawing cards forbid you from placing non-drawing cards until someone draws. Jacks force you to play a named (`desiredRank`) card unless someone plays a Jack on top of it or the player who threw it plays again. Aces change the suit (`desiredSuit`).
### Throwing more than one card at once
If you have more than one card of the same rank on hand, you may place any number of them on the stack at once. Bottom of the thrown cards must match the top card of the stack.
### Functional cards
Cards in Makao separate into two types: functional and non-functional. Non-functional cards have no special effect upon placing on the stack, while functional cards do. Here is the list of functional cards with their effects:
* Aces - allow the player who played them to choose a suit. Players have to match to ace rank or the chosen suit. 
* Kings 
  * King of Spades - previous player must draw five cards if he does not have a matching card that makes other player draw cards. Card drawing cards stack until someone draws.
  * King of Hearts - next player must draw five cards if he does not have a matching card that makes other player draw cards. Card drawing cards stack until someone draws.
* Jacks - allow the player who played them to choose a non-functional rank. Players until and including the player who played the valet have to match to the chosen rank. They cannot match to the valet's suit if any card was chosen. If valet is still the top card of the stack, any player can match to valet's rank and override original valet.
* Fours - next player must wait a turn without making a move if he does not have a four. Fours stack until someone does not have a four. 
* Threes - next player must draw three cards if he does not have a matching card that makes other player draw cards. Card drawing cards stack until someone draws.
* Twos - next player must draw two cards if he does not have a matching card that makes other player draw cards. Card drawing cards stack until someone draws.