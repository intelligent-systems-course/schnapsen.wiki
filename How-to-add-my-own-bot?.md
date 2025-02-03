# Adding a Custom Bot

This guide assumes you have successfully cloned the platform and installed it correctly using:
```sh
pip install -e .
```
We also assume you have created a new file containing your bot implementation. Let’s say the file is named my_bot.py, and it contains a class called MyBot that inherits from the Bot class. For example:
```python
from typing import Optional
from schnapsen.game import Bot, PlayerPerspective, Move

class RandBot(Bot):
    def get_move(self, perspective: PlayerPerspective, leader_move: Optional[Move],
    ) -> Move:
        # your own logic here instead of this dummy implementation
        return perspective.valid_moves()[0]
```
**Step 1: Place the File in the Correct Directory**
Move your my_bot.py file into the following directory: `src/schnapsen/bots` 

**Step 2: Update the __init__.py File**
Next, update the src/schnapsen/bots/__init__.py file to include your bot. Follow these steps:
    - Import your bot class.
    - Add it to the __all__ list.
Here is the example: 
```python
from .rand import RandBot
from .alphabeta import AlphaBetaBot
# Other provided bots
from .minimax import MiniMaxBot
# Import your bot
from .my_bot import MyBot

__all__ = [
    "RandBot",
    "AlphaBetaBot",
    # Other provided bots
    "MiniMaxBot",
    # Add your bot as a quoted string
    "MyBot",
]
```

Now, you should be able to import the bot from anywhere where the environment is active with: 
```python
from schnapsen.bots import MyBot
``` 
**Step 3: Import and Use Your Bot**
Once these steps are complete, you should be able to import your bot from anywhere in the active environment using:
```sh
from schnapsen.bots import MyBot
```
Now, your custom bot is ready to be used in the platform!