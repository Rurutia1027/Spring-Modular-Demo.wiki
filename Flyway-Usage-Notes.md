# Flyway Usage Notes 

## Purpose 
Flyway is used to manage database schema versioning and apply migrations consistently across environments. It does not generate sample data automatically; it focuses on structure and version control. 

---

## Folder Structure 
By default, Flyway expects migration scripts under: 
```
src/main/resources/db/migration
```

- **Naming convention**: `V<version_number>__<description>.sql`
- Example: `V1__create_user_table.sql`
Here: 
- **V** prefix indicates versioned migration.
- **__** separates version and description. 

## Applying Migrations 
- On application startup, Flyway automatically scans the migration folder and applies any **pending migrations** in version order. 
- Example: adding a new table or altering columns requires a new migration file with an incremented version number. 

---

## Best Practices 
- Increment versions sequentially(V1, V2, V3, ...) to avoid conflicts. 
- Do not modify already applied scripts in production; create a new migration for changes. 
- Use Flyway to track and maintain shared tables as well, by writing migration scripts that consider shard suffixes if needed. 
- Keep seed data separation in optional (e.g., V1_1__seed_initial_data.sql).

---

## Command-Line / Maven 
- Maven Plugins: 
```xml
<plugin>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-maven-plugin</artifactId>
  <version>10.15.0</version>
</plugin> 
```
- Spring Boot YAML Configs 

```yml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration # here delcare the folder to holding flyway execution migration scripts
    baseline-on-migrate: true
```

- Scripts under `locations` will be organized in this way: 

```bash 
src/main/resources/db/migration/
├─ V1__create_tables.sql        # schema creation
├─ V1_1__seed_default_data.sql  # seed/initial dataset
├─ V2__alter_user_table.sql     # later schema change
```

- Common commands: 
> `mvn flyway:migrate`: Apply pending migrations 
> `mvn flyway:clean`: Drop all objects in the DB (use this with caution)
> `mvn flyway:info`: Check applied and pending migrations 

---

## Integration with JPA / ShardingSphere 
- Flyway does not conflict with JPA's `ddl-auto=create` or ShardingSphere 
### Recommended approach: 
- Use Flyway for schema versioning
- Disable JPA auto table creation in production (`spring.jpa.hibernate.ddl-auto-none`) 
- Sharding tables should be created explicitly via migration scripts or programmatically if necessary. 

---

## Flyway Migration Table (`flyway_schema_history`)
### Purpose: 
Flyway uses this table to **track with migrations have been applied** to your database. It ensures migrations are **not run multiple times** and keeps a versioned history. 

### Default Table Name
`flyway_schema_history` -- this can be configured via `flyway.table` in `applicaiton.yml`.

### Important Columns 
- `installed_rank` -- Order in which migrations were applied
- `version` -- Version of the migration (e.g., V1, V2, ...)
- `description` -- Short description from the migration filename
- `type` -- Migration type (SQL, Java, etc.)
- `script` -- Filename of the migraiton 
- `installed_by` -- Database user who applied the migration 
- `installed_on` -- Timestamp when applied (this migration)
- `success` -- Whether the migration succeeded

### Workflow 
- Flyway checks this table to see which migrations are already applied 
- It applies any pending migrations in order
- Updates the table after each successful migration 

### Notes
- Don't manually modify this table unless you know what you're doing
- Useful for auditing database changes across environments
- Supports repeatable migrations for things like **seed data updates**. 