Welcome to the Filmograph wiki!

## Links ##

 * [Domain model diagram](http://tomasf.be/filmfacer/domain_model.html)
 * [Data model attributes](https://docs.google.com/spreadsheets/d/1mmjbC_yF5_dp3x-n0OJfU-qgyuG18qQ9tEEWEI2Ob9w): what attributes are present in which data structures (both TMDb's and our own).


## Setup ##

To setup a new machine:

1. Download the source code.
2. In the `settings` directory, rename `dummy_secrets.json` to `secrets.json` and fill in the values.  
   Also set the `POSTGRES_PASSWORD` environment variable.
4. [Get Docker](https://www.docker.com/products/overview).
5. In the project root directory, run `docker-compose up -d`.


## Testing ##

Run `py.test`.


## Migrations ##

If you altered the models in `data_model.py`, the database schema will also need to be altered to reflect this.
Whenever you commit such changes, including an Alembic migration script in your commit will ensure that the database schema is always in sync with the models in the source code.

Generate the Alembic script:
```
alembic revision --autogenerate -m "Description of changes."
```

Alter the database to reflect the source code. Apply necessary Alembic scripts:
```
alembic upgrade head
```

