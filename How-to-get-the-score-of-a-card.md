To get the score of a card, we use a `TrickScorer`. For a normal game of Schnapsen, there is the `SchnapsenTrickScorer`.
You first create an instance of it, and then you can get the score for a rank.

```python
from schnapsen.game import SchnapsenTrickScorer
from schnapsen.deck import Card


a = Card.ACE_CLUBS
scorer = SchnapsenTrickScorer()
score_of_card_a = scorer.rank_to_points(a.rank)
print (score_of_card_a)
```