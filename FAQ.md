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