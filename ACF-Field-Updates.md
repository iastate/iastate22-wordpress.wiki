# Some helpful scripts for migrating between different field schema 


## [1.0.83](https://github.com/iastate/iastate22-wordpress/releases/tag/1.0.83) Migration

Modal Cards `card_link` change [Diff](https://github.com/iastate/iastate22-wordpress/compare/1.0.82...1.0.83#diff-ae8d506b08c20ee6f3e29fb4be71bef65194bbb13622b4dd8d8bb6e1c133a26eR159)

```sh
wp search-replace '"acfcloneindex"' '"field_650def1eed3d6"' '*posts' --all-tables --include-columns=post_content --dry-run
```
_Remove `--dry-run` to run the migration_