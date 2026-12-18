# Changelog pepgen

All notable changes, grouped by topic. New entries go into the "Unreleased" section at the top; on every Live deploy it becomes a section with the date of the deploy.

Sections per version: Features, Security, Bugs, Removed, Maintenance (omit empty sections).

## Unreleased

### Maintenance
- PHP 8.3 is required (before: 8.2); CI tests PHP 8.3, 8.4 and 8.5
- CI uses `actions/checkout` 7 and `actions/cache` 6, which run on Node.js 24 (Node.js 20 is deprecated)
- Dependencies updated (18.12.): Monolog 3.13.0, `symfony/console`, `symfony/finder`, `symfony/yaml` 6.4.51, `symfony/string` 7.4.25; for development PHPUnit 10.5.67 and Guzzle 7.19.1 with psr7 2.13.8, which fix seven security advisories (Guzzle is only used by `php-coveralls`, production was not affected). Apart from these two, releases less than two weeks old are left out
- Tests for the error paths (copy, watermark, zip and cleanup failures, files that `clear` cannot remove, missing ePub and log directories in the health check) and for log entries without config values; the code is fully covered

## 2026-11-05 and earlier

### Features
- Health check for the monitoring: `GET /health` answers `200` or `503` with the result of cheap checks (config, original ePubs, writable directories and log file, zip program) as JSON, without paths or values and never cached, without writing anything; reasons of failures go to the error log
- Configurable timezone for the token (`timezone`, default Europe/Berlin)
- `clear public` also removes leftover temporary zip files
- The config file can be chosen via the environment variable `PEPGEN_CONFIG`

### Security
- ePub ids with path or shell characters are denied, `zip` runs without a shell
- Responses no longer contain paths, exception messages or stack traces
- Only POST requests with string parameters are accepted
- Tokens are compared in constant time
- Names, email addresses and valid tokens are no longer logged; default log level INFO
- No directory listing for the download folder

### Bugs
- `clear logs` cleared `base_path` + `epub_log_dir` without the defaults of the logger (installation directory, `/logs`); it now clears the directory the logger writes into
- Downloads failed between midnight and 1 or 2 am (date of the token in UTC)
- Already generated ePubs were generated again on every request
- Character sequences like `$1` in the watermark were treated as back references
- An interrupted zip left temporary files in the download folder and incomplete ePubs that were delivered later
- Temporary copies were not removed after a successful generation
- The log was not written into the configured log directory
- `clear`: exit code 1 for `--dry-run`, `--days` took precedence over `--all`, invalid `--days` values were not detected
- Details of denied requests followed the message in the log without separator

### Maintenance
- Log entries no longer contain the values of the config (files to replace, text pattern), which were the same for every request
- README: recommendation to allow `POST` requests only from the website or shop in the web server
- Patch updates (23.10.): `symfony/console`, `symfony/filesystem`, `symfony/process` 6.4.48, `symfony/string` 7.4.21, PHPUnit 10.5.66 (development); newer patches of `symfony/yaml`, Guzzle and `symfony/dependency-injection` left out as they were less than two weeks old
- The paths of the config are resolved in one place (`Config::getPath()`, `Config::getLogFile()`), used by the generation, `clear` and the health check
- Dependencies updated: Monolog 3, Symfony pinned to 6.4, abandoned `symfony/debug` removed; `composer audit` is clean
- Runs on PHP 8.2 to 8.5
- Tests run within their own installation in the temp directory and no longer delete real files
- CI tests PHP 8.2, 8.3 and 8.4 including code style; Travis CI removed
