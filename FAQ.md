## Can I call "move.suit" to get the suit of a valid move?

A move does not have a suit. The reason is that a move can be a regular move, a trump exchange, and also a marriage. What you can do is get the cards of a move, for example using move.cards,. This gives you a list of cards. For the individual cards, you can ask their suit using card.suit.


## How can you compare the scores if they are objects and have only the string representation?

The scores themselves are integers. The cards are objects. You can get their score:
```python
from schnapsen.game import SchnapsenTrickScorer
from schnapsen.deck import Card

s = SchnapsenTrickScorer()
points = s.rank_to_points(Card.QUEEN_CLUBS.rank)
print(points)
```

## What is the meaning of the different games I can play when running executables/cli.py?

**game-24**
will play a game with 24 cards by adding card 9.

**game-ace-one**
In this game the Ace card has a score of 1 point, in comparison to a normal game where the points of an Ace are 11.

**ml**
Commands:
  create-replay-memory-dataset
     this will create a dataset of 10k games for your ml bot that will be stored at schnapsen/ML_replay_memories.
  train-model
     allows you to train your bot; creates folder ML_models, with python file simple_model.
  try-bot-game
     play a game with your ml bot; to execute this command it requires the dataset and a trained model. 

**notification-game**
Plays a game with notification_example_bot against rand.

**random-game**
Will show how many games rand won against rand.

**rdeep-game**
Will show how many games rdeep won against rand.

**try-example-bot-game**
Plays a game between the example bot and rand.

