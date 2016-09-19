## Set it up

With webdesignio, you’ll easily have your website online quickly. First install the command line tool using npm and then run webdesignio within any directory you wish to publish onto the web. All you need to get started is:

1. Use [node.js](http://nodejs.org/) version 6 or newer
2. Install the command-line tool `npm install -g @webdesignio/cli`
3. Clone the boilerplate to get started `git clone https://github.com/webdesignio/website-boilerplate.git`
4. Make sure to change into the dir `cd website-boilerplate`
5. Install all dependencies `npm install && npm install --global surge`
6. Login into webdesignio (if you dont have an account, one will be created). `webdesignio login https://webdesignio.de`  
7. Login into surge (if you dont have an account, one will be created).`surge login`
8. Copy your surge credentials `cat ~/.netrc` and add the login data to ./.webdesigniorc.json``
	it should look like: 
```
{
  "url": "https://webdesignio.de",
  "id": "pa1nd",
  "token": "...",
  "config": {
    "domain": "<<SOME FREE SUBDOMAIN>>.surge.sh",
    "surge": {
      "email": "<<Surge email>>",
      "token": "<<Surge token>>"
    },
    "driver": "surge"
  }
}
```

## Run it
1. Start webdesignio `npm start`
2. Visit `http://localhost:3000`

## First deploy
1. Deploy your current directory `webdesignio deploy`
2. That's it.