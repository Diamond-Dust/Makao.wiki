## How do I make a bot?
Declaration (`.h`) and implementation (`.cpp`) files should be included in pull request. If the bot is made according to the rules and does not violate the intention of the project, it will be added to the competition.
### What rules must it follow?
* Your bot must have an unique name, distinct from every other included bot and project file.
* Your bot must inherit publicly from `Player` class.
* Your bot must declare and implement its own `std::vector<Card*> MakeAMove(Stack* stack, std::vector<int> otherPlayersCards, std::vector<int> otherPlayersStops)` function.
  * The function must return `std::vector<Card*>` with cards you desire to throw. The validity will be checked by the project and cards will be returned if invalid.
  * You must remove thrown cards from your `Hand` by yourself.
  * You can use `CanBePut` function from `Validity.h` to check whether a card from your hand can be put onto stack.
  * Project includes base `Player` class with a simple example of MakeAMove function.