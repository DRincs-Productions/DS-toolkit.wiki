Statistic: Manages the relationship of possible patners. Using the dictionaries has in memory only the variables to use, I recommend changing the slo values with set(), change(), get()

The best solution is to [extend](https://www.geeksforgeeks.org/extend-class-method-in-python/) this class to implement some other class ex: PhysicsStatistic(Statistic), GroceriesStatistic(Statistic) ...

## Sentimental Statistic
SentimentalStatistic: is a grosse example of an extension of Statistic() thought only of games for adults