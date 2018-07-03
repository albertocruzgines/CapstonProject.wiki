### Welcome to the Capstone Project wiki!



# Text variable
To analyze the text variable we create a class **TextCounts**. In this class we compute some basic statistics on the text variable. This class can be used later in a Pipeline, as well.

* **count_words** : number of words in the tweet
* **count_mentions** : referrals to other Twitter accounts, which are preceded by a @
* **count_hashtags** : number of tag words, preceded by a #
* **count_capital_words** : number of uppercase words, could be used to *"shout"* and express (negative) emotions
* **count_excl_quest_marks** : number of question or exclamation marks
* **count_urls** : number of links in the tweet, preceded by http(s)
* **count_emojis** : number of emoji, which might be a good indication of the sentiment



Finally we can see that there is no much diference between the proportion of tweet sentiments among hours of the day. There is some noise during the night hours but it is considered to be due to the number of tweets, which is significantly smaller durind that hour compared to the day hours (which are quite more stable in sentiment distribution).

So, in conclusion we can not use the hour of the week as direct indicator of the sentiment.