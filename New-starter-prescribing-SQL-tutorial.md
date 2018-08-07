Current documentation:

* [Getting started guide](https://github.com/ebmdatalab/prescribing-queries/blob/a4bf1a69382d5a1f5d6d9ad802aa4c9882202d58/README.md)
* Some sample queries can be seen in [this github issue tracker](https://github.com/ebmdatalab/prescribing-queries/issues?q=is%3Aissue+is%3Aclosed). In particular the "closed" issues (filter/tab at the top).
* Some [jupyter notebooks](https://github.com/ebmdatalab/jupyter-notebooks/). Not all of these query bigquery, so some will not be relevant.

How I suggest improving the documentation:

* The Getting Started Guide should be our primary source of documentation for the time being
* It should include a new section with links to useful resources about:
  * getting started with Jupyter Notebooks
  * introductory guide to sql. It should probably include a link to [this guide to JOINs](http://www.datamartist.com/sql-inner-join-left-outer-join-full-outer-join-examples-with-syntax-for-sql-server)
* It should link to a single Jupyter notebook which showcases the best examples of sample queries taken from the issue tracker (and/or elsewhere)
* All queries need to remember to include the `setting = 4` condition to exclude non-standard practices. (We should perhaps make a view for that, rather than having to remember to do it manually every time)
