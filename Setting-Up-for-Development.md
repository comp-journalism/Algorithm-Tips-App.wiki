This project has three main components that require setup:

1. Database
2. API
3. Frontend

# Database

We use a MariaDB (née MySQL) database. A test instance is running on AWS. If you need access, talk to Nick Diakopoulos.

# API

The API is written in Python 3. The list of packages used is in `requirements.txt`, allowing for easy setup with a `virtualenv`:

```bash
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt
```

To run the API, you can use either of the following commands:
```bash
DEBUG=true python -m api
# closer to how the production deployment actually runs
# you will need to install uwsgi for this. on Debian, this can be done with
# apt-get install uwsgi uwsgi-plugin-python3
DEBUG=true uwsgi api-dev.ini --plugin python3
```

The `DEBUG` environment variable allows cross-site session cookies for development (`localhost:8080` is cross-site from `localhost:3000`). ***Never set the DEBUG variable on production deployments.***

# Frontend

The frontend is written in JavaScript (via Node.js) in [Vue](//vuejs.org). [yarn](https://yarnpkg.com/) is used to set up the environment. After installing `node` and `yarn`:

```bash
cd frontend
yarn install
```

You can spawn a local development server with:

```bash
yarn serve
```

The CI on Github checks if tests pass on push, use the `yarn test` command to run them locally.