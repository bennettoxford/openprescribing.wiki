# Importing data

To import the data for a given month, start a screen session on largeweb2:

    screen -S import_{year}_{month}

Then run:

    cd /webapps/openprescribing/openprescribing/
    . ../.venv/bin/activate
    python manage.py fetch_and_import {year} {month}


## Manual fetches

Some data sources require manual fetching.  When you run the `fetch_and_import` command, you'll first be guided through fetching some data manually.

Once all such data sources have been fetched, the pipeline should run to completion.

Note that some data sources change only infrequently and so won't need re-fetching every time. In the absence of any other information a reasonable heuristic is to look at when the data was last downloaded: if that was last month then definitely re-download it; if it hasn't changed in the last year then it can probably be safely skipped.

## Success

When the pipeline has finished, a message will be sent to Slack.

A couple of manual tasks remain:

### Committing the changes to the smoke tests

On largeweb2, run:

    cd /webapps/openprescribing/openprescribing/
    git add pipeline/metadata/smoketests/
    git commit -m "Update smoke tests for {year}_{month}"
    git push

## Failure

If the import fails, a message will be sent to Slack.

You should reconnect to the screen session:

    screen -r import_{year}_{month}

There should be a traceback which will help you understand the problem. The traceback will also be recorded in the `formatted_tb` attribute of the corresponding `TaskLog` object.  Once you've understood and fixed the problem, you should add a comment to https://github.com/ebmdatalab/openprescribing/issues/571.

You should then re-run the `fetch_and_import` command, which will re-run the failed task and then continue.  Note that many tasks are not idempotent and so you may need to delete some data or fudge the command.