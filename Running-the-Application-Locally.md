## PostgreSQL Database
You will need the following:
* [PostgreSQL](https://www.postgresql.org/download/)

First, acquire a dump file from the current database setup. If you don't have one, [This page](https://www.postgresql.org/docs/8.1/static/backup.html) is very helpful in explaining how you would go about getting such a file, assuming you have access to the database. Second, login to your local postgres database, create a database called 'keydb', and create a user named 'postgres' with password 'postgres' that can access the database. Third, run `psql keydb < dump.sql` in your command prompt to import the dump file. This will create the proper tables and data in your local database.

## Django Back End
You will need the following:
* [Python 3.6](https://www.python.org/downloads/release/python-360/)
* [Pip](https://pip.pypa.io/en/stable/installing/)
* pipenv: `pip install --user pipenv`

Via terminal, cd into `app\backend` and run `pipenv install`, `pipenv shell`, and finally `manage.py runserver`. Leave this terminal window open, it's running the back end.

## React.js Front End
You will need the following:
* [Node.js](https://nodejs.org/en/download/)

In a new terminal window, cd into `myapp\frontend` and run `npm install` followed by `npm start`. A browser window should open up with the application.