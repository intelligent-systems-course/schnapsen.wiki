# Getting the Score of a Card in Schnapsen
To determine the score of a card in Schnapsen, you use a class called `TrickScorer`. For a standard game of Schnapsen, the specific implementation is the `SchnapsenTrickScorer`. This scorer provides a method to translate a card's rank into its corresponding point value.
## Steps to Use the Trick Scorer
### 1. Import the Necessary Modules
You need to import `SchnapsenTrickScorer` from the `schnapsen.game` module and `Card` from the `schnapsen.deck` module.
### 2. Create a Card
You can access predefined card constants (e.g., `Card.ACE_CLUBS`) or create your own card.
### 3. Create an Instance of `SchnapsenTrickScorer`
This object allows you to compute the score of card ranks. Initializes the trick scorer specifically for Schnapsen.  
### 4. Get the Card's Score
Use the `rank_to_points` method on the scorer instance, passing the rank of the card. This method returns the corresponding point value. Takes the rank of the card `a` (e.g., ACE) and returns its point value according to the rules of Schnapsen. 

## Example Code
```python
from schnapsen.game import SchnapsenTrickScorer  # Import the scorer
from schnapsen.deck import Card  # Import the Card class

# Define a card: ACE of CLUBS
a = Card.ACE_CLUBS

# Create an instance of the SchnapsenTrickScorer
scorer = SchnapsenTrickScorer()

# Get the point value of the card's rank
score_of_card_a = scorer.rank_to_points(a.rank)

# Print the score
print(score_of_card_a)
```

