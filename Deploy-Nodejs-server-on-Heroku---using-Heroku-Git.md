### Initial Work
1. Create or Login to your [Heroku account](https://id.heroku.com/login)
2. Install [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
3. Go to Heroku Dashboard and click on create a new app 
<img width="250" alt="image" src="https://user-images.githubusercontent.com/45160510/236726561-4c2560b8-0e6c-4447-91bd-7eb1e1c73e89.png"> <br/>
4. Once on Create your App page, add an available name for your app and click on create app button at the bottom of the form
<img width="720" alt="image" src="https://user-images.githubusercontent.com/45160510/236726806-0f70f534-d0be-4d7d-90e8-7c09221cb939.png"><br/>
5. Scroll down to where you can find instructions to deploy using Heroku Git and follow the instructions carefully: <br/>
* Go into the terminal and cd into your project repo or server directory, in our case ` cd squad-debugging-darlings/backend` and then type in `heroku login` to log in to the Heroku CLI
> Note: You will be prompted to login to the Heroku CLI on your browser.

* Once logged in go back into the terminal, where you should see a log in success message.
* Create a new Git repository for Heroku by typing `git init`. This should initialize an empty git repository
> Note: if you already have a github remote origin added you can skip this and just add a new reote URl as in the next step
* Add a remote url for your git repository by typing `heroku git:remote -a sample-app-name`

***

### Setting up Procfile
Once the git repository is initialized and remote url has been added, we need to make some changes in our repo/directory.
1. Create a new file with the name Procfile (no extension) and add `web: npm run start`. The idea is that this should pick up whatever start script you have setup in your package.json, for example in our case start script looks something like this: `"start": "nodemon ./routes/server.js"`

2. If you already have a `.gitignore` file, make sure you remove .env from there because Heroku needs access to your environment variables such as any connection strings. 
> Make sure your DO NOT have a port set in your .env file and you are using process.env.PORT in your server since Heroku automatically sets the port for your server to run on.
If your dont have a `.gitignore` please create one and add node_modules/ to it. We don't need to push these.

***

### Deploy your application
Now you are all set to deploy your application to Heroku.
1. `git add .` --> to add all the files to deploy
> Note: I usually check the files I am trying to add by doing `git status` this way I make sure I am not pushing any files that are not needed.
2. `git commit -am"deploying ti Heroku"
3. `git push Heroku <branch-name>` 
> Note: Heroku's documentation usually says `git push Heroku master`, however, they are assuming the branch you want to deploy is master, whereas in our case we have main branch that is our default branch or the master branch.

4. Once it's successfully deployed, you will get a URL to your deploy server. Copy and paste that to your browser to see if the shows the welcome endpoint. To further test if all the other endpoints work, please use Postman or Postman like services or test it with your Frontend.

> Note: Some useful Heroku CLI commands https://devcenter.heroku.com/articles/heroku-cli-commands

***
### Video
https://user-images.githubusercontent.com/45160510/236730961-d02218a8-980d-4e08-9284-77b819a5d13f.mov




