# docker-container
Postgres docker container

### Docker commands

* login to the postgres container

      docker exec -it <container_id> /bin/bash

* connect to the postgres-db database

      psql -U postgres -d postgres-db

* should be able to run create/select sql statements within the container.

  ![img.png](img.png)

