# Deploying the API

There are two helper scripts on the server (`start-api.sh` and `stop-api.sh`) which handle starting and stopping the service. The API is run via `uwsgi` and hidden behind an `nginx` instance. To run it manually (without the script), use:

```bash
source venv/bin/activate # on the server, uwsgi is installed inside the virtualenv
nohup uwsgi api.ini & # run the API such that it will not stop when you log out of SSH
```

To stop it without the script, use:

```
source venv/bin/activate
uwsgi --stop api.pid
```

# Deploying the Frontend

These instructions assume you have already [set up a dev environment](https://github.com/comp-journalism/Algorithm-Tips-App/wiki/Setting-Up-for-Development).

First, build the production distribution:

```
cd frontend
yarn build
```

This then needs to be placed in the `nginx` web directory (`/var/www` on our server) and ownership set to `nginx:nginx`.