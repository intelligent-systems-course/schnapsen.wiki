## Can I call "move.suit" to get the suit of a valid move?

A move does not have a suit. The reason is that a move can be a regular move, a trump exchange, and also a marriage. What you can do is get the cards of a move, for example using move.cards,. This gives you a list of cards. For the individual cards, you can ask their suit using card.suit.