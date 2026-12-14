# Janeway CDL Utils

A janeway plugin that contains management commands used by cdl staff

See also: [janeway_ezid_plugin](https://github.com/eScholarship/janeway_ezid_plugin)

## Management commands

### General
* `janeway_version` - Prints the current version of Janeway, the git remote, the current git branch, commit hash,
    and last log line (Requires gitpython module: pip install gitpython) [used for sentry config]
* `set_login_notice <on/off> <journal code or all> (--message <path-to-file> )` - sets login notice and activates/deactivates display
* `set_default_preferred_timezone` - Find users with no preferred_timezone and set it to US/Pacific

### Journals

* `delete_journal <journal_code> (--dry-run) (--no-prompt)` - Deletes the journal including articles, files and file histories and removes associated files from storage.  `--dry-run` will print output without actually deleting anything.  `--no-prompt` will run the command without confirming, used for testing *not recommended for command line use*
* `delete_issue <issue_id> (--dry-run)` - Fully delete an issue including articles and associated objects
* `push_db_metrics (--profile <aws_profile_name>)` - Pushes current journal, article and file counts to AWS CloudWatch metrics.  You may optionally provide a profile name or if you are using an IAM role you can add it in the settings file as METRICS_ROLE.
* `push_sentry_metrics (--profile <aws_profile_name> --daysago <number>)` - Push the average transaction time for a 24 hour period by default the previous 24 hour period but you may optionally provide a number of days ago to push previous data.  AWS authentication is the same as for `push_db_metrics`.
* `archive_articles filepath user-id` - Archives all articles given a list of ids from a file.


#### OJS Migration

These management commands were created in order to import, report or correct data that was imported from OJS.
When we complete migration from jschol to janeway I recommend we archive them.

* `add_licenses_by_issue <journal_code> <import_file>` - Adds cc license information to a given journal from a jschol export. You can create the expected input file with the following query to the jschol DB `SELECT volume, issue, attrs->>'$.rights' as rights FROM issues WHERE unit_id = 'journal_code'`;
* `no_arks <journal-code>` - Reports published articles in a given journal that don't have an associated eScholarship ark
* `no_correspondence_author <journal-code>` - Reports articles in a given journal that don't have a correspondence author
* `backfill_review_assignments` - Backfills review assignment comments to a given journal


### Other migrations

Created for one time migrations that are now complete (recommend we archive)

* `import_filetext` - used in PG migration
* `import_manifold` - imports exported data from manifold server

### Preprints
* `add_preprint_authors <preprint_id> <import_file> (--overwrite)` - Add preprint authors defined in a csv to the given preprint.  By default authors are appended to the existing author list. If `--overwrite` is used delete existing authors first then add authors in file.  File should have the headings: `Preprint ID,Author Order,First Name,Middle Name,Last Name,Email,Affiliation`. Preprint ID is optional but if given it should match the preprint id given as an input.
* `add_publisherdoi_by_preprintdoi <import_file>` - Add published dois to preprints by preprint dois. The import file is expected to be a comma separated csv with the heading: `journal DOI, preprint DOI`. The dois in the import file are expected to start with `https://doi.org`.
* `move_preprints <active-user> <proxy-user>` - Merges metadata associated with a proxy user into a specified user account.  This account may be actived or not but it should be one that could be activated in the future.
* `import_earth`
* `import_eer`
* `import_plos2EA`


### Should we archive these?
* `duplicate_last_names`
* `missing_workflowlogs_report`
* Finding orphan stuff commands: I wrote these in order to clean up the dev and stage servers after deleting a lot of journals without deleting all their files correctly.  Don't know if they are really worth keeping at this point
> * `find_orphan_articles`
> * `find_orphan_directories`
> * `find_orphan_file_objs`
> * `find_temp_dirs`
> * `find_unlinked_files`


## Override back office templates

In `settings/base.py` (currently in role repo) we add a directory where janeway will look for back office templates before it looks in the default janeway directory:

```
admin_index = TEMPLATES[0]["DIRS"].index(os.path.join(BASE_DIR, 'templates', 'admin'))
TEMPLATES[0]["DIRS"].insert(admin_index, os.path.join(BASE_DIR, 'plugins', 'cdl_utils', 'admin'))
```

Currently the only template we're overriding `admin/core/manager/index.html` where some links are not available for all users.


## Disable Login

In order to disable logins you can add the DisableLoginMiddleware to the middleware section of the settings.

```
'plugins.cdl_utils.middleware.DisableLoginMiddleware',
```

And add the disable login setting set to true:

```
DISABLE_LOGIN = True
```

## Tests

The test suite can be run in the context of a janeway development environment.  The general command (assuming the plugin is installed in a directory called 'cdl_utils'):

```
python src/manage.py test cdl_utils
```

If you are using a lando development environment:
```
lando manage test cdl_utils
```
