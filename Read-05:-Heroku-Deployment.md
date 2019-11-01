The steps I took to deploy Heroku on my to computer were open my terminal;

brew install heroku/brew/heroku

heroku login
git clone https://github.com/heroku/node-js-getting-started.git
cd node-js-getting-started (I forgot this step the first time and it threw me off) 
heroku create
git push heroku master
heroku ps:scale web=1 (to test if it's running)
then: 
heroku logs --tail (to view your logs)

Then we will use node.js to deploy our files to a Heroku server by pushing our files to the heroku master