## Read Data from Autonomous Database

Basically, there are two important and a little bit complicated things to manage:
* How to manage secrets (the password)
* How to manage the Wallet

To manage in a secure way the password (to connect to ADWH) we have two options:
1. To handle it locally in a repository
3. To use a Vault

In this first note, I'll describe, with some details, the option n.1

### Steps:
1. Download the Wallet from the ADWH administrator page
2. Upload the wallet inside the Notebook
3. Create a repository
4. Store credentials inside the repository
5. Upload the wallet content to the repository


6. Check the connection uri
7. Use the DatasetFactory to connect to the DB

### Create a repository
Using a repository you can store the password to connect to the DB schema locally, without using a Vault, in a way that not show the pwd inside any Notebook

To use a repository you need these two imports

```
from ads.database import connection
from ads.database.connection import Connector
```

Then, in a Notebook only used to set up the repository, create a dictionary

```
credential = {'database_name': 'dbtst1_medium',
             'username': 'DEMO1',
             'password': 'xyz',
             'database_type':'oracle'}
```
and, finally, store everything inside the repository

```
database_name = "dbtst1_medium"

connection.update_repository(key=database_name, value=credential)
```

At this point, in any other Notebook, you can use the info (and therefore the password stored inside the repository, using

```
repo = connection.get_repository(key=database_name)
```

### Connection URI
At this point, it is useful to chek that the connection URI has this format

```
oracle+cx_oracle://DEMO1:xyz::@dbtst1_medium
```

where xyz is the password and dbst1_medium is the connection string, resolved inside the tnsnames.ora file.

### Read data from ADWH

```
from ads.dataset.factory import DatasetFactory

customers_df = DatasetFactory.open(connector.uri, format="sql", table=query)
```
Where query is a valid SQL query

### Example:

https://github.com/luigisaetta/data-science-bp/blob/main/test_adwh_conn.ipynb

### Other options

Here, we have used ADS DatasetFactory to connect to ADWH. DatasetFactory used cx_Oracle behind the scene.

Another option is to use SQLAlchemy+cx_Oracle. This second option is explored in another Notebook.
