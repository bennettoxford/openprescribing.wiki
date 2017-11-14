# Importing data

To import the data for a given month, start a screen session on largeweb2:

    screen -S import_{year}_{month}

Then run:

    cd /webapps/openprescribing/openprescribing/
    . ../.venv/bin/activate
    python manage.py fetch_and_import {year} {month} --settings=openprescribing.settings.production


## Manual fetches

Some data sources require manual fetching.  When you run the `fetch_and_import` command, you'll first be guided through fetching some data manually.

Once all such data sources have been fetched, the pipeline should run to completion.

## Success

When the pipeline has finished, a message will be sent to Slack.

A couple of manual tasks remain:

### Committing the changes to the smoke tests

On largeweb2, run:

    cd /webapps/openprescribing/openprescribing/
    git add pipeline/metadata/smoketests/
    git commit -m "Update smoke tests for {year}_{month}"
    git push

### Running the NCSO manual reconciliation

On largeweb2, run:

    cd /webapps/openprescribing/openprescribing/
    . ../.venv/bin/activate
    python manage.py reconcile_ncso_concessions --settings=openprescribing.settings.production

and follow the instructions.

## Failure

If the import fails, a message will be sent to Slack.

You should reconnect to the screen session:

    screen -r import_{year}_{month}

There should be a traceback which will help you understand the problem. The traceback will also be recorded in the `formatted_tb` attribute of the corresponding `TaskLog` object.  Once you've understood and fixed the problem, you should add a comment to https://github.com/ebmdatalab/openprescribing/issues/571.

You should then re-run the `fetch_and_import` command, which will re-run the failed task and then continue.  Note that many tasks are not idempotent and so you may need to delete some data or fudge the command.