Use api-sports

Select a random sport from NBA, Basketball, Football(soccer), and Baseball

Call the selected api:
https://v3.football.api-sports.io
https://v1.basketball.api-sports.io
https://v1.baseball.api-sports.io
https://v2.nba.api-sports.io

Pick a random game using todays date and store gameid, teams, time, selected api
If no games today, choose another sport 

Store information in signup db, games

At 11pm, Call api used and check which team won. Update db
At beginning of next day, go through users table and see if their current pick was right. If it was, add 1 to streak. Otherwise streak goes to 0. 
