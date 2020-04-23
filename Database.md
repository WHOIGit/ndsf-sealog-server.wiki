Sealog's database is a [MongoDB](https://www.mongodb.com).

## Database Structure

The default database name is `sealogDB`, defined in [`db_constants.js`](../blob/master/config/db_constants.js.dist).


## Maintenance Notes

### Working with Docker

#### Where are the database files?

The [`docker-compose.yml`](../blob/master/docker-compose.yml) defines a named volume called `database`. The design of Docker generally makes 


Prefix commands with:

    docker-compose [additional options] exec mongo ...

This can be understood as "execute the command `...` inside the container used by the `mongo` service defined inside my `docker-compose.yml` file."

This assumes that Sealog is running (e.g., with `docker-compose up -d`). Pass the `-T` option after `exec` if you are piping data in.

Remember that this command is executed inside Mongo's container, which does not have the host filesystem mapped into it.


### Backing up and Restoring

See the [Mongo manual](https://docs.mongodb.com/manual/core/backups/).

    mongodump --db=sealogDB_alvin --archive > alvin.20200423.archive
    mongorestore --archive < alvin.20200423.archive

To rename the database while restoring, include the arguments `--nsFrom='sealogDB_alvin.*' --nsTo='sealogDB.*'`.
