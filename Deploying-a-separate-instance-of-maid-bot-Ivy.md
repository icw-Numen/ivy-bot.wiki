**_Note:_ Ignore this if you simply want to add maid bot Ivy to your server. Instead, simply go to her bot page, then add her. Only follow the steps on this page if you want to host another instance of the bot yourself**

If you do plan to deploy a separate instance of her with the source code from this repository, though, worry not! It's relatively straightforward (hopefully): 

## First, make sure you have the following ready:
1. [A Heroku account](https://signup.heroku.com/login)
2. [A mLab account](https://mlab.com/signup/)
3. A Discord account (so you can access the ["My Apps" page here](https://discordapp.com/developers/docs/intro))
4. [A Google account for its API](https://console.developers.google.com/apis/)

## Now follow this (yes, I know this looks intimidating, but it's not too complicated):
1. [Create a new Heroku account](https://signup.heroku.com/login) if you haven't already
2. [Install the Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) if you haven't
3. Open your command prompt/terminal
4. Make sure that you're able to run ```heroku``` on your terminal. If it doesn't seem to run, add the path to the Heroku CLI's bin folder to your Operating System's "Path" environment variable.
5. Type ```heroku login``` to log in to Heroku
6. Type ```heroku [your name of choice here]```. This will create a new Heroku app. Anything should work as long is it's available
7. [Open Discord's developers' documentation page](https://discordapp.com/developers/docs/intro)
8. Click on "My Apps", then on "New App"
9. Give it a name. Icon and description are optional. Click on "Create a Bot User" then on "Yes, do it!"
10. Scroll down to "Bot" section. Click on "click to reveal" and copy the token that shows up
11. Open Heroku's website, log in, click on the app you've created previously, then click the "Settings" tab.
12. There, create a Config Var name "TOKEN" and paste the token from above into its value field. Leave this page open
13. Login to your Discord client, turn on Developer Mode in your "User Settings"
14. Right click on your name in any server's user list and click "Copy ID"
15. Go back to the Heroku app's "Settings" and create a new Config Var named "OWNERID" with the ID you just copied as its value
16. Login to your mLab account, create a new MongoDB deployment. Select AWS and the free plan.
17. CLick on the newly created deployment, copy the URI on the page that looks like 
```mongodb://[user here]:[user password here]@[something].mlab.com:[port here]/[db name here]```. 
Also, create a new user on this db to fill in the [user_here] and [user_password] fields.
18. Go back to the Heroku "Settings page" and create a new Config Var named "MONGODB_URI" with the URI you just copied as its value
19. [Open your Google API app's "Credentials" page](https://console.developers.google.com/apis/) (you can find it by clicking on the key icon on the left)
20. Click on "Create crendentials" and copy the key. Then, click on "Library". Scroll down and enable the YouTube Data API
21. Go back to Heroku and create a new Config Var named "YOUTUBEAPIKEY" and set its value with the key you just copied
22. Now, go back to your command prompt/terminal
23. Type ```cd <folder/directory here>``` to change your current directory to wherever you want to save her source code to
24. Type ```git clone https://github.com/icw-Numen/ivy-bot.git```. You should now have her source code downloaded to your PC now
25. Type ```cd ivy-bot``` to access your local clone of the repository you just downloaded
26. Type ```git push heroku master```. This should deploy the bot. (If you ever get disconnected, just repeat step 5., 25., and 26.)
27. To invite it to your server, open your Discord app's ["My Apps" page](https://discordapp.com/developers/docs/intro), click on "Generate OAuth2 URL" (just check Administrator and then copy the URL), and then add to your server by visiting the URL you just copied (Select your server fromthe drop-down menu, then click on "Authorize")
28. The bot should now be on your server. Whew!