**Dataset description:**

The data used in the visualization, training and testing of the aforementioned models was obtained from kaggle.com (a crowd- sourced, data-sharing platform), is owned by Karan Gadiya, and was scraped from the videogame, FIFA 19. The data reflecting the attributes of thousands of players is legitimate and influenced by their actual performances in matches. The original dataset contained data for players in every position but for this project, a subset of the original dataset was taken by only selecting the outfield players. The outfield players were then grouped into four main positions.

This dataset contains 21 features and 11,829 cases, where each case is a player. Out of the 21 features, only one is a categorical feature. The following table lists and provides a detailed description of the 21 features.

| **Feature** | **Type** | **Description** |
| ---- | ---- | ---- |
| 1. Age | Numerical | A player's age in years. |
| 2. Weight | Numerical | A player's weight in pounds. |
| 3. Height | Numerical | A player's height in inches. |
| 4. Speed | Numerical | In game rating of a players speed based on real life performance. On a scale of 0 to 99 (ex. 42 speed is slow and 95 speed is extremely fast). |
| 5. Strength | Numerical | In game rating of a players strength based on real life performance. On a scale of 0 to 99. |
| 6. Agility | Numerical | In game rating of a players strength based on real life performance. On a scale of 0 to 99. |
| 7. Jumping | Numerical | In game rating of a players jumping based on real life performance. On a scale of 0 to 99. |
| 8. Stamina | Numerical | In game rating of a players stamina based on real life performance. On a scale of 0 to 99. |
| 9. Weak.Foot | Numerical | In game rating of a players weak foot based on real life performance. On a scale of 1 to 5 (ex. A player who is a right footed who has a weak foot rating of 1 means his left foot is very bad, and if the player has a weak foot rating of 5 means that the weak foot is as good as the right foot). |
| 10. Skill.Moves | Numerical | In game rating of a players skillfulness on the ball based on real life performance. Also on a scale of 1 to 5. |
| 11. Body.Type | Categorical | Type of body frame for the player. Contains three values, {Lean; Normal; Stocky}. |
| 12. Acceleration | Numerical | In game rating of a players acceleration based on real life performance. On a scale of 0 to 99. |
| 13. ShortPassing | Numerical | In game rating of a players short passing ability based on real life performance. On a scale of 0 to 99. |
| 14. LongPassing | Numerical | In game rating of a players long passing ability based on real life performance. On a scale of 0 to 99. |
| 15. Balance | Numerical | In game rating of a players balance based on real life performance. On a scale of 0 to 99. This attribute is needed for high physical performance in making quick turns and battles. |
| 16. Reactions | Numerical | In game rating that measures how quickly a player responds to on field situations around them. On a scale of 0 to 99. |
| 17. Aggression | Numerical | In game rating of a players aggression based on real life performance. On a scale of 0 to 99. |
| 18. ShotPower | Numerical | In game rating of a shooting power based on real life performance. On a scale of 0 to 99. |
| 19. Movement | Numerical | In game rating of a players ability to move into intelligent positions on the field during open play, based on real life performance. On a scale of 0 to 99. |
| 20. BallControl | Numerical | In game rating of a players ball control ability based on real life performance. On a scale of 0 to 99. |
| 21. Composure | Numerical | In game rating of a players composure based on real life performance. On a scale of 0 to 99. A higher value indicates a player can perform well when under pressure from opponents. |

The dataset contain four classes. These classes span across all the outfield positions. The trained machine learning algorithms will use the features listed above to classify each case to a position. The classes “CB”, “FB”, “CM” and “ST” populate about 26.1%, 23.5%, 22.5% and 27.9% of the dataset respectively. Below is a table of the four classes and the size of each class. It can be noticed that the number of cases between the classes are approximately evenly distributed, so the classes are not extremely imbalanced to implement any more balancing techniques.

| **Class** (Player Position) | **Number of cases** |
| ---- | ---- |
| Center Back (CB) | 3088 | 
| Full Back (FB) | 2778 |
| Striker (ST) | 2664 | 
| Center Midfielder (CM)| 3299 | 
| **Total:** | **11829** |

