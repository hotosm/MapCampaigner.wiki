## Docker Install

This will install an osm-reporter container and then run the application with the source code from flask_project mounted into the osm-reporter container.

```
sudo apt-get install python-pip git
sudo pip install docker-compose
git clone git@github.com:hotosm/field-campaigner.git
cd field-campaigner
cd deployment
make run
```

And then you can visit http://0.0.0.0:64000

## Manual Install For Development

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