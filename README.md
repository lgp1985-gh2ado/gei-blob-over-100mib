# Direct GitHub push with a file over 100 MiB

The trigger adds a regular Git blob of exactly 104,857,601 bytes. GEI can admit files of this size; a normal GitHub push introducing that blob should reject it. Test with a new blob on a disposable destination, not a blob already present after import.

This repository contains synthetic data only. It is a source fixture, not a record of a migration result.

[Documented migration limits](https://docs.github.com/en/migrations/using-github-enterprise-importer/ado/understand-migrations-from-azure-devops-to-github#limitations-on-migrated-data)
