This is FastNews git project. FastNews is a news article recommendation system that adapts to your needs and does it in a sleek, user-friendly manner. You initially tell us what are your interests only once, then we analyze your choice of articles to better and better recommend articles that will interest you.

![Screenshot of the layout](http://oi62.tinypic.com/2ag94ds.jpg)

The system has been produced in three steps:

* The first one is a crawler that scrapes the news webpages and extracts the important components. The components are sorted as titles, text, dates etc.
* Then we pass this on to a parser system that extracts keywords with the help of NLP libraries (in order to reject most common words and such) that will represent the article content.
* Finally, this information is given to an UI in order to connect a set of user account keywords to our database of up-to-date articles.

This way, the most relevant articles can be presented to an user. Each time a new news link is provided by the user, this is incorporated into the user's account by extracting the keywords of it.