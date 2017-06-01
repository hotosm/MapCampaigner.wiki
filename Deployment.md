# Docker Install

This will install an osm-reporter container and then run the application with the source code from flask_project mounted into the osm-reporter container.

Makes sure to have docker-compose installed
```
sudo apt-get install python-pip
sudo pip install docker-compose
```

Clone the repo:
```
git clone git@github.com:hotosm/field-campaigner.git
```

Run the docker container:
```
cd field-campaigner
cd deployment
make build
make run
```

And then you can visit http://0.0.0.0:64000

# Manual Install For Development

Clone the repo:
```
git clone git@github.com:hotosm/field-campaigner.git
```

Then setup a venv:
```
cd field-campaigner
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
```

Now run it:
```
python runserver.py
```

And then visit http://127.0.0.1:5000/

# After Install

You will need to register apps in the http://openstreetmap.org/ to get the secret and consumer key. 

### Getting Keys

Register a new OAuth application on openstreetmap.org:
```
Go to your user page
Click 'my settings'
Click 'oauth settings'
At the bottom, 'Register your application'
Fill in the form & submit
Copy & Paste the secret & consumer key
```

Put the secret and consumer key to secret.py located in field-campaigner/flask_project/secret.py as below:

```
OAUTH_SECRET = '9f95RUKTXS5n9tDRjmrY8rzCYAztVd6yGjQrnX7S'
OAUTH_CONSUMER_KEY = '8rxeThT7aWhL7bCUH8k33M51V2u9PwSm8hAXxOVa'
```