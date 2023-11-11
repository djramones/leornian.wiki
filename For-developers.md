**WORK IN PROGRESS: Sorry for the inconvenience, but these pages still have to be filled out!** Please do feel free to drop questions in the [forum](https://github.com/djramones/leornian/discussions), and we’ll prioritize answering those.

---

# Development environment and setup

Leornian is a standard Django application and many conventional workflows should work, but here are some notes for a recommended setup.

Required:

- Python version: 3.10
- Formatter: [Black](https://black.readthedocs.io/en/stable/)

Recommended:

- Linux, specifically Ubuntu 22.04 LTS
- Visual Studio Code, with the following extensions:
    - [Pylint](https://marketplace.visualstudio.com/items?itemName=ms-python.pylint)
    - [Black Formatter](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter)

Virtual environment and dependencies:

- It is recommended to create the virtual environment under `venv/`, and using the standard library, e.g. `python3 -m venv venv`.
- Before installing the Python dependencies (from `requirements-lock.txt`), see the [`psycopg` docs on local installation](https://www.psycopg.org/psycopg3/docs/basic/install.html#local-installation). On Ubuntu 22.04, this means having to do: `sudo apt install python3-dev libpq-dev build-essential`.

Database (PostgreSQL): after creating the database and user, execute the following to [optimize connections, as recommended in the Django docs](https://docs.djangoproject.com/en/dev/ref/databases/#optimizing-postgresql-s-configuration):

    ALTER ROLE <myprojectuser> SET client_encoding TO 'utf8';
    ALTER ROLE <myprojectuser> SET default_transaction_isolation TO 'read committed';
    ALTER ROLE <myprojectuser> SET timezone TO 'UTC';
    GRANT ALL PRIVILEGES ON DATABASE <myproject> TO <myprojectuser>;
    ALTER ROLE <myprojectuser> CREATEDB; -- to allow creation of test DB

Settings:

- Create a `.env` file using `.env.dist` as template and guide.
- For the `SECRET_KEY`, this Python snippet can be used to generate a secure value:

        import string
        import secrets
        choices = string.ascii_letters + string.digits
        print(''.join(secrets.choice(choices) for i in range(64)))
