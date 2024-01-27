We assume you have cloned the platform and got it installed correctly (with pip install -e .). We assume you created a new file with a bot in it. Let's say that file is called `my_bot.py`, and that it contains a class called `MyBot`, which inherits from the `Bot` class, i.e., something like this:

```python
from typing import Optional
from schnapsen.game import Bot, PlayerPerspective, Move

class RandBot(Bot):
    def get_move(self, perspective: PlayerPerspective, leader_move: Optional[Move],
    ) -> Move:
        # your own logic here instead of this dummy implementation
        return perspective.valid_moves()[0]
```

Now, we suggest placing this file in the `src/schnapsen/bots` directory and adding the bot to the `src/schnapsen/bots/__init__.py` file, in the same way it is done for the other bots, i.e. both import the bot and add it to the list.

```python
from .rand import RandBot
from .alphabeta import AlphaBetaBot
# some other provided bots here
from .minimax import MiniMaxBot
# and your both added
from .my_bot import MyBot

__all__ = ["RandBot", "AlphaBetaBot", 
# more provided bots here
 "MiniMaxBot"
# and your bot, as a quoted string
 "MyBot"
]
```

Now, you should be able to import the bot from anywhere where the environment is active with: 
```python
from schnapsen.bots import MyBot
``` 