## Previewing measures

Measures can be previewed on the live site without having to merge and deploy them. These preview measures aren't shown to users by default (and they are not included in any alerts) but you can view them if you know their URL.

You can also see a list of the currently active previews by visiting:
https://openprescribing.net/measure/?show_previews=true

Preview measures will be automatically rewritten so that they:
 * Start with the name "PREVIEW:"
 * Have an ID which starts `preview_`
 * Have all their tags removed

To preview a measure first find the version of the measure file you want on Github. You can grab this by browsing your branch or if you have a PR open you can go to the Files tab, click the three dots next to the measure filename and select 'View file'.

Then run the ebmbot command:
```
@ebmbot op measures preview [github_url]
```

This can take about 10 minutes to run. Eventually it should respond with something like:
```
Measure can be previewed at:
https://openprescribing.net/measure/preview_lplutein/

When you've finished remember to delete the preview with:
@ebmbot op measures delete_preview preview_lplutein
```

## Deploying a measure

Once you're happy with the state of the preview (and have deleted it) you can merge the PR.

This should automatically deploy. Just wait for the notification in the `#technoise` channel:
```
A #deploy just finished. Changes here: https://github.com/ebmdatalab/openprescribing/compare/...
```

Once the deploy has finished you can make the changes live by running:
```
@ebmbot op measures recalculate [measure_id]
```

This may take 10 or so minutes to run. If you've just made changes to the tags or description of an existing measure (i.e. nothing that would affect the calculated measure values) then you can use the much faster process:
```
@ebmbot op measures import [measure_id]
```