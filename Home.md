Welcome to the kickermost wiki!

**Open Tasks:**  
~~1. Parse the RSS-Feed for WorldCup live tickers~~  

~~2. Implement the PollingThread~~  
~~2.1 Scan the RSS-Feed by using the RssParser~~  
~~2.2 Request live ticker data irregularly for each URL in the feed (30-90sec).~~  
~~2.3 Transform the live ticker data into the exchange DTO structure. The PushingThread has to decide, which messages are needed to send to mattermost.~~  

~~3. Implement the PushingThread~~  
~~3.1 Regularly scan the exchange DTOs for new liver-ticker requests to send~~  
~~3.2 Create a text file in the /kickermost/tmp/ directory for each live ticker, to remember, which requests have been sent to mattermost (to avoid duplicate messages sent to mattermost)~~

4. Use a properties file to define...  
~~4.1 .. the URL of the RSS-Feed~~  
4.2 .. which type of messages should be sent to mattermost. ('ALL' or 'GOAL, RED_CARD, PENALTY', etc)  
~~4.3 .. the amount of seconds for the PollingThread to wait until the next request is performed.~~  