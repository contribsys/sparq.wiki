Sparq uses `pressly/goose` for database migrations. Migrations are simple SQL files in `db/migrate` and are stored within the sparq binary for distribution. Each SQL file contains an Up section and a Down section which together should be idemponent.

# Migrating your Database

After upgrading the sparq binary you'll use `sparq migrate` to upgrade your database to the latest schema. If your database version does not match the binary's expected version, it will tell you what is wrong.

If you upgrade your binary, sparq will not start until you run `sparq migrate` to ensure it's using the expected database schema.