# Changelog

All notable changes to this project will be documented in this file.

## [0.6.0] - 2025-01-30

### Added

- Building Classification 2018 (Rakennusluokka_2018)
  - Classification codes and mappings
  - Building classes integration into reporting system
  - Property type filtering with explanatory notes
- Comprehensive debug functions
- Linux shell script equivalent of `startdev.ps1`
- `lukittu` field to kohde table to indicate if the kohde is locked

### Changed

- Enhanced property type handling:
  - Improved property formation logic and validation
  - Enhanced type definition algorithms
  - Enhanced address number matching
  - Improved basic fee registry data processing
- Upgraded code documentation for better maintainability
- Fixed PostgreSQL 16 compatibility issues with DevDB public schema privileges

### Documentation

- Updated README.md with new features and configurations
- Added comprehensive code documentation
- Improved debug message clarity

## [0.6.1] - 2025-02-13

### Added

- Rakennusluokka_2018 integration:
  - Added to rakennukset view with selite
  - Enhanced building classification support
- QGIS project improvements:
  - New separate layers for kohdetyypit
  - Migration system for QGIS projects
  - Documentation for QGIS project migrations
- Lopetusilmoitus handling enhancements
- Enhanced logging and debugging capabilities
- Null date option in velvoite reports
- Type checking mode (basic) for Python analysis

### Fixed

- Kohdetyyppi determination logic:
  - Improved rakennusluokka_2018 checks
  - Enhanced building type validation
- Query optimizations:
  - Added proper parentheses in kohde filtering
  - Improved velvoite ordering with DESC, id DESC
  - Enhanced date range handling
- Kompostitietojen processing and validation
- Building data processing improvements:
  - Enhanced DVV building data handling
  - Improved building cluster logic
  - Better ownership and resident matching

### Changed

- Enhanced documentation:
  - Added QGIS project migration guide
  - Updated README.md with new configurations
- Improved data validation in velvoite system
- Optimized building data processing:
  - Added PRT tracking
  - Enhanced logging for building processing
  - Improved transaction handling

## [0.6.2] - 2025-02-17

### Fixed

- Velvoite processing repaired:
  - Fixed velvoite processing
  - Fixed Kohteiden loppupvm handling

## [0.6.3] - 2025-03-25

### Added

- Kohdetyyppi updates:
  - Kohteet that have changes in their rakennukset will now recheck and update their kohdetyyppi_id

### Fixed

- Kompostori processing fixes:
  - Kompostorin kohteet will no longer fail depending on a SQLAlchemy coin flip
  - Fixed a rare crash where sheet header was treated as a number instead of text

### Changes

- Log and comment changes:
  - Added slightly more identifiable log statements to several sections of code for improved debugging
  - Updated some outdated comments to match current functionality
- Report changes:
  - Report will now filter kunta based on kiinteistotunnus instead of postinumero

## [0.6.4] - 2025-04-4

### Fixed

- Building clustering logic fix
  - Compare whole cluster to each potential building as a whole instead of per building

## [0.6.5] - 2025-04-16

### Added

- Added scripts for checking database role assignments and resetting database

### Fixed

- Fixes to bat file password handling

## [0.6.6] - 2025-05-07

### Added

- Added script for taking subsets of data from given dataset
- Added script for encrypting and decrypting whole datasets

### Fixed

- Fixes to import_dvv.sql where one column is written in wrong format

## [0.6.7] - 2025-05-27

### Added

- File containing default pseudonymization fields

- Database
  - Several new columns
  - Kunta column to v\_\_rakennukset view
  - Updated QGis project

### Fixed

- Tests
  - Fixed most automated tests to work with current code
  - Enabled usage of tests in Linux operating systems
- Pseudonymizer
  - Fix for file replacer

## [0.6.8] - 2025-05-30

### Added

- A check during kohde creation which can remove a rakennus from kohde
  - Checks for changes in residents and owners
  - Is there a new resident and have they lived there longer than the last poimintapvm
  - Is the mover the buildings owner
  - Removes rakennus from kohde depending on results
- Added poimintapvm to database

### Fixed

- Tests
  - Some additional fixes to tests
  - Increased the amount of test rows in test data

## [0.6.9] - 2025-06-13

### Added

- Added import_hapa command for easy hapa data import

### Changed

- Kohde alkupvm is now dynamic and will use either owner or resident starting date and default to poimintapvm if neither is available
- If Kohde would end due to a building leaving it, it will be marked as expired and removed after active contracts and shipments have been moved to a new Kohde

## [0.6.10] - 2025-06-23

### Fixed

- Kohde geometry will now be updated to match when building geometry is updated

### Added

- Added table descriping the scope of automated tests within the codebase

### Changed

- Switched Kunta_out value source to building.kunta column instead of kiinteistotunnus or postal address

## [0.6.11] - 2025-06-25

### Fixed

- Old kohde data will now be handled correctly when multiple expiring kohde objects are clustered together

## [0.7.0] - 2025-07-2

### Fixed

- Fixed a situation where an osapuoli who is the last resident and owner moved out of a building but would still be considered as current owner, failing to end the Kohde

## [0.7.1] - 2025-09-03

### Fixed

- Fixed mistake in migration files where some changes were being overwritten by repeatable migrations

## [0.7.2] - 2025-09-24

### Fixed

- Fixed incorrect kompostori ilmoitus, lopetus ilmoitus and kuljetus matching behaviour
- Fixed mistake in check_and_update_old_other_building_kohde_kohdetyyppi function where it did not account for null loppupvm
- Fixed mistake in check_and_update_old_other_building_kohde_kohdetyyppi function where it only affected kohdetyyppi 8

### Added

- Added AKP jätetyyppi
- Added AKP based sekajäte velvoite and velvoitemalli

### Changed

- Failure of biojäte yhteenvetomalli now returns "biojäte puuttuu"
- Removed tyhjennysväli päätös from sekajätevelvoite
- Altered sekajäte velvoite calculations
- Some changes to Kohde velvoite listings

## [0.7.3] - 2025-09-29

### Fixed

- Fixed mistake in Kuljetustieto import that caused extra kohde assignments to buildings
- Fixed issue with Kompostori and Kohde matching
- Fixed issue where determine_kohdetyyppi would not respect kayttotarkoitus_koodi
- Fixed issue where some Kohde and Rakennus linkings would not be cleared as expected, causing other glitches

### Changed

- Kuljetusliike name is now visible in kuljetukset
- Other small UI updates

## [0.7.4] - 2025-10-31

### Fixed

- Fixed issue where Osapuolenrooli would not be shown in osapuoli lists in QGIS
- Fixed issue where Viranomaispäätös would not correctly detach from Rakennus and thus Kohde when multiple buildings were removed at once
- Fixes to several velvoite views and functions to ensure velvoiteyhteenveto-entries are generated correctly for Biohapa Kohde

### Added

- New Jätetyyppi "Monilokero"
- AKP velvoite will now be shown on QGIS map

### Changed

- Kompostori will now get on_kimppa value from "Kompostoria käyttää useampi asunto/rakennus" value
- Kompostori-ilmoitus will now read column ”Kompostoria käyttävien asuinhuoneistojen lukumäärä” instead of ”Kompostoria käyttävien rakennusten lukumäärä”
- Jätetyyppi "Aluekeräys" has been changed to "Aluekeräyspiste"

## [0.7.5] - 2025-11-26

### Fixed

- Fixed various issues related to velvoite and velvoiteyhteenveto results
- Fixed Report AKP column
- Fixes to QGIS object detail views

### Added

- New Jätetyyppi velvoiteyhteenveto for wrong sekajäte tyhjennysvali with missing Biojäte
- Maanmittauslaitos map layers for QGIS
- Streetview layer for QGIS
- Kuljetustiedot and Kompostorit layers for QGIS

## [0.7.6] - 2026-02-20

### Fixed

- Fixed Cryptography version to patch a critical vulnerability in encrypted data
- Fixed issue where Hapa and Biohapa velvoite was not assigned to kohde outside taajama
- Jätteen kuvaus field was missing from data

### Added

- Liete information is now transferred when old kohde ends
- Liete Kuljetustiedot ja Peltolevitys can now be read into database
- Liete Kompostointi, kaivotiedot
- Liete velvoitteet and QGis layers
- Separate layers for deleted Kohde and Rakennus objects
- Layer for showing sewer areas
- Added a database table for storing log information about data import commands, whether they succeeded or not
- Fixes to migration configuration

## [0.7.7] - 2026-03-30

### Fixed

- Fixed issue where Pienpuhdistamo was not receiving correct source information from liete kompostori
- Fixes to pseudonymization fields
- Several fixes for lietevelvoitteet where the periods would allow overlap between multiple velvoitteet
- Fixes viemari velvoite where it existing made the check return ok for all eternity

### Added

- Reports now have liete information such as kuljetus, kaivo, liete viemäri and liete komposti
- Added liete tilaaja name, address and postal code

### Changed

- Jätelaji naming has been slightly changed to match source data

## [0.7.8] - 2026-06-03

### Added

- REST API with authentication for the new frontend:
  - Azure App Registration scripts and authentication flow
  - Endpoints for import log, reports, licences, dashboard overview and task management
  - Ability to start and stop (abort) running tasks
  - Version info added to the healthcheck response
  - Secure WebSocket log streaming
- SharePoint integration:
  - Download files and folders from SharePoint to the server
  - Move, delete and create folders in SharePoint
  - Upload kohdentumattomat files and log files to SharePoint for review
  - SharePoint audit logging
- Batch jobs for running commands en masse without requiring user actions
- File upload with analysis of row count, data type and header validation
- Tool for searching a kohde by address (Kohdehaku)
- New kohdetyyppi "Sote" with data import support and QGIS layers
- Handling for kompostointi lopetusilmoitukset, including liete kompostointi
- Explanations for velvoite rules and fulfilment rules

### Fixed

- Fixed issue where reports would sometimes miss the PRT
- Fixed viemäri import error report fetching usernames incorrectly
- Fixed kiinteä jäte velvoiteyhteenveto "vapautettu" check not considering all buildings
- Fixed velvoiteyhteenveto result when biojäte is missing and sekajäte has the wrong tyhjennysväli
- Jätelaji_id values now match Lahti definitions in kuljetustiedot and sopimukset
- Fixed several error reports (virheraportit)
- Fixed postal code file import to accept other values and to be read from the data folder correctly
- Fixed a migration error
- Ensured an old kohde does not remain active without buildings

### Changed

- Velvoiteajo now reassigns velvoitteet for all kohteet
- Updated velvoite views to show velvoite loppupvm
- DVV data is re-checked when a kohde is terminated
- Updated the QGIS project
- Updated system documentation

## [0.7.9] - 2026-09-24

### Fixed

- Fixed issue where sharepoint upload would crash process and prevent saving of data to db

## [0.8.0] - 2026-10-15

### Fixed

- Fixed issue where log would fail if given non cp1252 compatible characters on windows systems
- Fixed issue where large report would cause the process to stop due to excess memory usage
- Fixed issue with dump restore where all access rights were dropped

### Changed

- System events and other logs have been made clearer so that users have easier time identifying them and what was run on each

## [0.8.1] - 2026-10-26

### Fixed

- Data sheet headers are compared case-insensitively in all validity checks and in the pre-analysis
- The repeatable migrations of the views `v_rakennukset`, `v_yli_5_asunnon_kohteet` and `v_kohteen_viranomaispaatokset` can be run again on an existing database and no longer change the view owner
- `R__z_ensure_correct_permissions.sql` runs again, so the four materialized views that the repeatable migrations recreate in this release stay owned by `jkr_admin` with their privileges

### Added

- Deploy pipeline in GitHub Actions (`.github/workflows/deploy.yml`): a merge to `develop`, `test` or `main` deploys to dev, test or prod, and prod waits for approval by another developer. Azure login with OIDC, no stored credentials
- The pipeline runs the migrations in the migration job before updating the backend; a failed migration leaves the backend untouched
- A prod deploy tags the commit and the image with the version and creates the GitHub Release
- Bash deploy scripts (`deploy/`) for building the image in ACR and deploying the backend, with rollback to the previous image on failure
- Version check for pull requests to `test` and `main`
- README: branching strategy, release process and manual deployment

### Changed

- The version is set only in `pyproject.toml`; the API and CLI report it from the package metadata
- `release.yml` updated and can be called from the deploy pipeline
- Dockerfile base image pinned to a digest; Dependabot proposes digest updates
- Images are built from a clean checkout of the commit and deployed by digest
- Deploy logs mask resource names and identifiers, because the repository is public
- A rollback does not run migrations, so the database stays as it is: in the pipeline a manual run with an image tag, by hand `SKIP_MIGRATIONS=1 deploy/deploy-backend.sh <env> <tag>`

### Removed

- The legacy migration test workflow (`test.yml`); the CI test gate runs the migrations and tests in every pull request

## [0.8.2] - 2026-12-03

### Added

- The GitHub Release also contains the CLI package `jkr-X.Y.Z.zip` that the AVD installation fetches: the wheel and the scripts. It was added by hand before
- Auditor role migrations to ensure correct permissions
- Database dumps (`/db/dump*`, `/db/restore`) can be stored in an Azure Blob container instead of the mounted Azure Files share. The backend uses blob storage when `JKR_DUMPS_STORAGE_ACCOUNT` is set and authenticates only with its user-assigned managed identity (`JKR_DUMPS_IDENTITY_CLIENT_ID`); the container is `JKR_DUMPS_CONTAINER` (default `dbdumps`). Without these variables the dumps stay in `JKR_DBDUMP_DIR` (default `/dbdumps`) as before
- Dump retention: after each successful dump, dumps older than `JKR_DUMPS_RETENTION_DAYS` (default 30 in blob storage, off for the local directory) are deleted. The newest dump is always kept

### Changed

- The CLI package takes the scripts from the repository. Earlier packages had older versions of `cherrypick_data.py`, `import_and_create_kohteet.bat`, `import_posti.sql`, `tulosta_raportti.sql` and `update_huoneistomaara.sh`
- `pg_dump` and `pg_restore` run through a temporary file (`JKR_DUMPS_TMP_DIR`, default the system temp directory) that is always removed. A dump that cannot be saved to storage marks the task failed, and the dump/restore lock stays held until the upload or download is done
- Uploading a dump with the name of an existing dump returns 409 instead of overwriting it
- Dump file names include seconds (`<db>_dump_YYYYMMDD_HHMMSS.backup`)
- Dump names starting with a dot or containing path separators or control characters are rejected (400)
- Transport data import (`jkr import`): a customer whose transports are all already in the database (same kohde, waste type, start and end date) is no longer written to the error report `kohdentumattomat_kuljetukset.csv` as unallocated. The number of skipped duplicate transports is recorded in the import log instead (`Tietokannassa jo olleita kuljetuksia ohitettu duplikaatteina: N`)
- The year import scripts (`2022.sh`–`2025.sh`, `2024_start.sh`) mask the database password as `password=***` in the `Suoritetaan:` line of their log files in `scripts/logs`. The command itself still gets the password

### Removed

- The `POST /ogr2ogr/import` endpoint. It put the database password in the task command, which `GET /tasks` and `GET /tasks/{id}` returned to any signed-in user. Nothing used the endpoint: the DVV import runs `import_and_create_kohteet.sh`, which passes the password in `PGPASSWORD`

### Documentation

- `docs/azure-arkkitehtuuri.md`: section 5.1.1 on the pg_dump backups in blob storage: resources per environment, access, environment variables, retention and auditing
