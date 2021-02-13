Please follow the following instructions to set up the dev environment:

* Clone the git repository using : `git clone git@github.com:zshanahmed/dams.git`
* Change into directory: `cd dams`
* Create and and activate virtual environment
    1. `python -m venv venv`
    2. `source venv/bin/activate`
* Installing required packages:
    * `pip install -r requirements.txt` (if you're using Python 2)
    * `pip3 install -r requirements.txt` (if you're using Python 3)
* Run Django Migrations: `python manage.py migrate`
* Create Superuser: `python manage.py createsuperuser` (I will send you username and password - leave the email address blank)
* Running server: `python manage.py runserver`