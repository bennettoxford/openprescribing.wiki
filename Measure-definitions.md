This page documents some of the fields on `Measure` objects.  If in doubt, talk to a coder!

#### `numerator_is_list_of_bnf_codes`

This indicates whether the measure's numerator is computed by aggregating prescribing for a number of presentations with known BNF codes.  As of 2019_02, it is `True` for all but the `lpzomnibus` and `ghost_generics` measures.


#### `numerator_bnf_codes`

This is a list of BNF codes of presentations that have appeared in the measure's numerator in the last three months.  It is used by the `measure_numerators_by_org` API endpoint, which is used to show a breakdown of presentations contributing to variation.

This should not be set in the measure definition file, and is populated by `import_measures`.  In most cases, `import_measures` can use the `numerator_where` and `numerator_from` fields to populate this field.  In some cases, the creator of a measure will have to set `numerator_bnf_codes_query`.


#### `numerator_bnf_codes_query`

This is a query that can be used to populate `numerator_bnf_codes`.  It need only be set when:

* the `numerator_from` doesn't include the `normalised_prescribing_standard` table (probably because it's a view that has already aggregated prescriptions, eg [opioidome](https://github.com/ebmdatalab/openprescribing/blob/master/openprescribing/frontend/management/commands/measure_definitions/opioidome.json))
* the measure is dependent on time (eg [sildenafil](https://github.com/ebmdatalab/openprescribing/blob/master/openprescribing/frontend/management/commands/measure_definitions/sildenafil.json), where the list of BNF codes in the numerator is time-dependent, or [lpneedles](https://github.com/ebmdatalab/openprescribing/blob/master/openprescribing/frontend/management/commands/measure_definitions/lpneedles.json), where the numerator `JOIN`s on a table containing price information, which changes in time)