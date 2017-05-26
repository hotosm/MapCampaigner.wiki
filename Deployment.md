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