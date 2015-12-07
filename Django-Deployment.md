TODO

# Database

When you start the application without an existing database, you first must create it. To do so, use

    python3 manage.py migrate

This command will use all your migration files to create a new database named `db.sqlite3`.