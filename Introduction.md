All about this FootballAnalytics project:

**Topics covered:**
1. Why this project
2. What is this project
3. What is the approach
4. What are the next steps

**Why this project:**
I got inspired by FIFA world cup 2018. Croatia's mesmerizing performance led to prompting of the question regarding underdogs. Also, I am very passionate about playing football.

**What is this project:**
This project is aimed at using the player, season, tournament level football data to find interesting insights and ultimately answer the following questions:
1. How do you identify an under dog?
2. How to predict an outcome of a match?

To answer these questions, plan is to analyse the data at a much basic level. Taking the data and and right away applying the Machine Learning models will be shortsighted. 

**What is the approach:**
Progress so far-
1. I have scrapped the data using python and selenium (as Opta subscription is very expensive). The website from where I scraped the data from reports the Opta data, so the data quality can be assumed to be good
2. I had cleaned, wrangled and merged multiple parameters into one master dataset ("beautiful_game.csv")
3. These have around 50 features for a player
4. Currently solving for -
   How to best classify a new player (in categories like Goalkeeper, Midfielder, defender, forward)
   Use case: This can help club managers to put (based on their data) young players in the best playing position when 
   choosing players from B and C leagues to A league.

**What are the next steps:**
1. Above problem will give an idea of what are the most important features of different classes (goalkeeper, defenders, midfielders, forwards) of players. 
2. From above clustering analysis would be done to identify if there is a need to further divide the classes (like defenders into left back and right back - as their role is different from central defenders)
3. Based on these feature of a class of players (and based on these positions of players) we can actually find attack and defense strength of a player (again; based on their roles on the field).
4. Post this we can actually create simulations of players playing in different teams and leagues - As to how they come together and play as a team in an international event like Football world cup (then we can answer questions like - was Croatia's underdog team could have been identified through data?)

To finally predict an outcome of a match, following are the steps that would be followed:
1. Calculate player level attack and defense strength 
2. Calculating team level attack and defense strength from a player level
3. Using Poisson's distribution to finally predict the outcome of a match 





