Welcome to the Filmograph wiki!

## Links ##

 * [Domain model diagram](https://drive.google.com/file/d/0Bx2eJK9dPdlhUThSbENyWkJ3akU/view?usp=sharing) (open in [draw.io](https://www.draw.io/) to zoom in)
 * [Data model attributes](https://docs.google.com/spreadsheets/d/1mmjbC_yF5_dp3x-n0OJfU-qgyuG18qQ9tEEWEI2Ob9w): what attributes are present in which data structures (both TMDb's and our own).


## Setting up a new machine ##

1. Make sure you have Python 2.7 installed.
2. Run `pip install -r requirements.txt`.
3. (Soon: [Install PostgreSQL](http://www.postgresql.org/download/)).
4. In the `secrets` directory, rename `dummy_secrets.json` to `secrets.json` and fill in the values.
5. Run `python webapp.py` to start a local development server.

## Testing ##

Run `py.test`.
