# The Research Question

Coming up with a good research question can be tough, and we recommend that you start out with some simple questions, and work up to bigger ones. Be careful not to be too ambitious, but don't make things too easy on yourself either. A good research question makes use of the things we've learned in the Intelligent Systems course, but potentially also of topics which will be considered later in the curriculum.

## Examples of Research Questions

Here are some examples of varying complexity:

- **What is the impact of different types of knowledge?** Can we find generic rules (and formalize them) so that they outperform a random player?
- **Can we come up with some good features for the ML bot?** You should aim to delve a little deeper: what makes a good feature? How can we validate this experimentally?
- **Can we come up with a really good heuristic?** Again, evaluate this experimentally.
- **What other reasoning can be applied to improve gameplay?** Think of things like spatial reasoning and temporal reasoning.
- **Can we take some of the ideas of AlphaGO and use them to learn other strategic aspects as well?**
- **Which machine learning models work best?** What makes a good machine learning model for Schnapsen?
- **What is the effect of different kinds of training data on the performance of a bot?**
- **How much training does a bot need to learn to imitate another bot?**
- **Which features work well, and how does the choice of model affect the choice of features?**
- **Which of the players made can beat a good human player?** Which ones "feel" the most intelligent? This is ambitious because it requires interactive experiments with human subjects, which is always time-consuming. (Especially since the players must be rated on skill first.)
- **Can we build a deep learning model to learn a heuristic from a very raw representation of the game state?** What do the intermediate representations it learns mean? Remember, building something isn't enough; you have to study its behavior as well.
- **If we modify the game such that we have more cards, does that affect how much training data a machine learning bot needs to perform well?**
- **If we modify the game such that card values are drawn from a distribution at the moment they are played** (e.g., play a card, roll a dice, subtract one if even, add one if odd), can a reinforcement learning bot still learn how to play? (This is a pretty hard question.)

## Designing a Research Question

One option to design a research question is to think as follows:

1. **Modify an existing bot or create your own.**
2. **Choose suitable baselines to compare your bot with.** This can be bots to play against, which are often variations of your bot.
3. **Choose a variable you want to vary.**
4. **Measure a dependent variable.** This is often games won/lost, but can also be something else like playing speed.
5. **Analyze how the dependent variable changes.**

## Additional Resources

You can also get inspiration from the [Some papers for inspiration](https://canvas.vu.nl/courses/77653/pages/some-papers-for-inspiration) page.
