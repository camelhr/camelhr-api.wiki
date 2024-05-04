#### What is `dbmigrator` & how it works?
The `dbmigrator` is database migration tool. The `dbmigrator` uses [goose](https://github.com/pressly/goose) under the hood to perform database migrations. Check this [main.go](https://github.com/camelhr/camelhr-api/blob/main/cmd/dbmigrator/main.go) file which is the starting point for migration.

- Build `dbmigrator`

You can build the `dbmigrator` using below command
```
go build -trimpath -v -o ./bin/dbmigrator ./cmd/dbmigrator
```

The output binary will be created at `./bin/dbmigrator` path.

You can list the supported flags and arguments using below command
```
./bin/dbmigrator -h
```

- Create migration files

You can use the `dbmigrator` to create migration files. (The other way is to use `goose create` command). The advantage of using `dbmigrator` is that you don't need to install goose and the migration files will be created directly under the configured directory.

To create migration files using `dbmigrator`, use the below command
- SQL migration
```
./bin/dbmigrator create <filename> sql
```

- Go migration
```
./bin/dbmigrator create <filename> go
```

The output file will be generated under the default migration directory which is `./migrations`

- Run the migration
You can trigger the migration using below command
```
export DB_CONN="postgres://${PGUSER}:${PGPASSWORD}@${PGHOST}:5432/${PGDATABASE}?sslmode=${PGSSLMODE}" 
./bin/dbmigrator up
```

Or you could also run it using go
```
go run ./cmd/dbmigrator/main.go -db_conn=postgres://${PGUSER}:${PGPASSWORD}@${PGHOST}:5432/${PGDATABASE}?sslmode=${PGSSLMODE} up
```

Above examples are related to `up` migration. You could also specify other supported commands in place of `up`. To know about supported commands, run `./bin/dbmigrator -h`

The [Dockerfile](https://github.com/camelhr/camelhr-api/blob/main/Dockerfile) builds and adds the `dbmigrator` binary to app image along with `migrations` directory and `api` binary. The [docker-compose.yml](https://github.com/camelhr/camelhr-api/blob/main/docker-compose.yml) file is also run the dbmigrator from the image, thus the migrations will be performed automatically.

- How it works?
  - You create migration files as explained above
  - When you run `dbmigrator up` it internally run `goose up` with the default/overridden flags
  - Internally, Goose keeps track of which migrations have been applied by creating a table in your database (usually called `goose_db_version`). Each time a migration is applied, an entry is added to this table.
  - If you need to undo a change, you can run the `dbmigrator down` command. This applies the "down" migration for the highest-versioned migration that has been applied, effectively undoing it.
  - In addition to `up` and `down`, it also supports `redo` (which undoes and then re-applies the latest migration), `status` (which shows the status of all migrations) etc commands. List all supported commands using `./bin/dbmigrator -h`
  - Please note that the path to the migrations directory is used only for SQL migrations. Go migrations are found via the Go import path, not the file system path.

  - Internal mechanism (not necessary to know but it is good to be aware of)
  > Note: Notice that there is an import statement (`_ "github.com/camelhr/camelhr-api/migrations"`) in [main.go](https://github.com/camelhr/camelhr-api/blob/main/cmd/dbmigrator/main.go) file. This import simply means that the `init()` functions from all the go migration file will be invoked at the start. This will register the migration to goose which then performs it based on the timestamp. Because of this import, all the go migration files will be included in the binary upon build. The sql files can not be imported, so they will be referred from the directory. Goose will internally derive the migration sequence and execute migration files accordingly.
  
  - What will happen if I delete the go migration file from the directory after the binary is built? - In this case goose will still run the migration because the go file code is internally present in the binary.
  - What if I add a new go migration file to the directory after the binary is built? - In this case goose will detect that there is a new go migration file in the folder which is not present in binary. It will fail the migration and show an error message saying the file is not registered. 