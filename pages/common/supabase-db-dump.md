# supabase-db-dump

> Dump schema, data, or roles from a Supabase database.
> More information: <https://supabase.com/docs/reference/cli/supabase-db-dump>.

- Dump the linked project's schema to a file:

`supabase db dump --file {{supabase/schema.sql}}`

- Dump only table data to a file:

`supabase db dump --data-only --file {{supabase/seed.sql}}`

- Dump only custom cluster roles:

`supabase db dump --role-only --file {{supabase/roles.sql}}`

- Dump a specific schema:

`supabase db dump --schema {{schema_name}} --file {{supabase/schema.sql}}`

- Dump data using `COPY` statements instead of `INSERT` statements:

`supabase db dump --data-only --use-copy --file {{supabase/data.sql}}`

- Show the `pg_dump` command that would run without executing it:

`supabase db dump --dry-run`

- Dump from a self-hosted Postgres database:

`supabase db dump --db-url {{postgresql://postgres:password@localhost:5432/postgres}} --file {{schema.sql}}`
