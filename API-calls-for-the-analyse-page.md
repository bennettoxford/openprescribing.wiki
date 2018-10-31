Here's a list of the API calls that get made when showing different charts on the analyse page:

* [cerazette vs nothing, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
     * code: 0703021Q0BB
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=nothing)
     * keys: nothing
     * org_type: ccg
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
     * org_type: ccg
* [cerazette vs nothing, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
     * exact: true
     * q: 11M,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
     * code: 0703021Q0BB
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=nothing)
     * keys: nothing
     * org_type: ccg
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
     * org_type: ccg
* [cerazette vs nothing, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
     * exact: true
     * q: 11M,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
     * code: 0703021Q0BB
     * org: 11M
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=nothing&org=11M)
     * keys: nothing
     * org: 11M
     * org_type: practice
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
     * org_type: practice
     * q: 11M,
* [cerazette vs nothing, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,)
     * exact: true
     * q: L84613,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
     * code: 0703021Q0BB
     * org: 11M
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=nothing&org=11M)
     * keys: nothing
     * org: 11M
     * org_type: practice
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
     * org_type: practice
     * q: 11M,
* [cerazette vs desogestrel, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,)
     * exact: true
     * q: 0703021Q0,
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
     * code: 0703021Q0BB
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0)
     * code: 0703021Q0
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
     * org_type: ccg
* [cerazette vs desogestrel, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
     * exact: true
     * q: 11M,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,)
     * exact: true
     * q: 0703021Q0,
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
     * code: 0703021Q0BB
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0)
     * code: 0703021Q0
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
     * org_type: ccg
* [cerazette vs desogestrel, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
     * exact: true
     * q: 11M,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,)
     * exact: true
     * q: 0703021Q0,
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
     * code: 0703021Q0BB
     * org: 11M
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0&org=11M)
     * code: 0703021Q0
     * org: 11M
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
     * org_type: practice
     * q: 11M,
* [cerazette vs desogestrel, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,)
     * exact: true
     * q: L84613,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,)
     * exact: true
     * q: 0703021Q0,
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
     * code: 0703021Q0BB
     * org: 11M
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0&org=11M)
     * code: 0703021Q0
     * org: 11M
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
     * org_type: practice
     * q: 11M,
* [cerazette vs total list size, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
     * code: 0703021Q0BB
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=total_list_size)
     * keys: total_list_size
     * org_type: ccg
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
     * org_type: ccg
* [cerazette vs total list size, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
     * exact: true
     * q: 11M,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
     * code: 0703021Q0BB
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=total_list_size)
     * keys: total_list_size
     * org_type: ccg
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
     * org_type: ccg
* [cerazette vs total list size, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
     * exact: true
     * q: 11M,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
     * code: 0703021Q0BB
     * org: 11M
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=total_list_size&org=11M)
     * keys: total_list_size
     * org: 11M
     * org_type: practice
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
     * org_type: practice
     * q: 11M,
* [cerazette vs total list size, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,)
     * exact: true
     * q: L84613,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
     * code: 0703021Q0BB
     * org: 11M
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=total_list_size&org=11M)
     * keys: total_list_size
     * org: 11M
     * org_type: practice
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
     * org_type: practice
     * q: 11M,
* [cerazette vs STAR-PUs, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
     * code: 0703021Q0BB
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=star_pu.oral_antibacterials_item)
     * keys: star_pu.oral_antibacterials_item
     * org_type: ccg
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
     * org_type: ccg
* [cerazette vs STAR-PUs, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
     * exact: true
     * q: 11M,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_ccg](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
     * code: 0703021Q0BB
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=star_pu.oral_antibacterials_item)
     * keys: star_pu.oral_antibacterials_item
     * org_type: ccg
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
     * org_type: ccg
* [cerazette vs STAR-PUs, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
     * exact: true
     * q: 11M,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
     * code: 0703021Q0BB
     * org: 11M
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=star_pu.oral_antibacterials_item&org=11M)
     * keys: star_pu.oral_antibacterials_item
     * org: 11M
     * org_type: practice
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
     * org_type: practice
     * q: 11M,
* [cerazette vs STAR-PUs, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
   * [org_code](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,)
     * exact: true
     * q: L84613,
   * [bnf_code](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
     * exact: true
     * q: 0703021Q0BB,
   * [spending_by_practice](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
     * code: 0703021Q0BB
     * org: 11M
   * [org_details](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=star_pu.oral_antibacterials_item&org=11M)
     * keys: star_pu.oral_antibacterials_item
     * org: 11M
     * org_type: practice
   * [org_location](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
     * org_type: practice
     * q: 11M,

And here's a list of the charts that make each API call:

* [bnf_code/?format=json&exact=true&q=0703021Q0,](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,)
  * [cerazette vs desogestrel, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
* [bnf_code/?format=json&exact=true&q=0703021Q0BB,](https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,)
  * [cerazette vs nothing, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs total list size, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
* [org_code/?format=json&exact=true&q=11M,](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,)
  * [cerazette vs nothing, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs total list size, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
* [org_code/?format=json&exact=true&q=L84613,](https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,)
  * [cerazette vs nothing, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs total list size, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
* [org_details/?format=json&org_type=ccg&keys=nothing](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=nothing)
  * [cerazette vs nothing, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
* [org_details/?format=json&org_type=ccg&keys=star_pu.oral_antibacterials_item](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=star_pu.oral_antibacterials_item)
  * [cerazette vs STAR-PUs, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
* [org_details/?format=json&org_type=ccg&keys=total_list_size](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=total_list_size)
  * [cerazette vs total list size, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
* [org_details/?format=json&org_type=practice&keys=nothing&org=11M](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=nothing&org=11M)
  * [cerazette vs nothing, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
* [org_details/?format=json&org_type=practice&keys=star_pu.oral_antibacterials_item&org=11M](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=star_pu.oral_antibacterials_item&org=11M)
  * [cerazette vs STAR-PUs, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
* [org_details/?format=json&org_type=practice&keys=total_list_size&org=11M](https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=total_list_size&org=11M)
  * [cerazette vs total list size, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
* [org_location/?format=json&org_type=ccg](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg)
  * [cerazette vs nothing, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs total list size, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
* [org_location/?format=json&org_type=practice&q=11M,](https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,)
  * [cerazette vs nothing, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs total list size, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
* [spending_by_ccg/?format=json&code=0703021Q0](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0)
  * [cerazette vs desogestrel, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
* [spending_by_ccg/?format=json&code=0703021Q0BB](https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB)
  * [cerazette vs nothing, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs total list size, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
* [spending_by_practice/?format=json&code=0703021Q0&org=11M](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0&org=11M)
  * [cerazette vs desogestrel, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
* [spending_by_practice/?format=json&code=0703021Q0BB&org=11M](https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M)
  * [cerazette vs nothing, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs nothing, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs desogestrel, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
  * [cerazette vs total list size, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs total list size, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
  * [cerazette vs STAR-PUs, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)




This was generated with the following:

```
import subprocess
from collections import defaultdict

numerators = [
    ('cerazette', 'numIds=0703021Q0BB'),
]

denominators = [
    ('nothing', 'denom=nothing'),
    ('desogestrel', 'denomIds=0703021Q0'),
    ('total list size', 'denom=total_list_size'),
    ('STAR-PUs', 'denom=star_pu.oral_antibacterials_item'),
]

highlights = [
    ('nothing', 'org=CCG'),
    ('a CCG', 'org=CCG&orgIds=11M'),
    ('practices in a CCG', 'org=practice&orgIds=11M'),
    ('one practice in a CCG', 'org=practice&orgIds=L84613'),
]

chart_to_api_calls = defaultdict(list)
api_call_to_charts = defaultdict(list)

for numerator in numerators:
    for denominator in denominators:
        for highlight in highlights:
            title = f'{numerator[0]} vs {denominator[0]}, highlighting {highlight[0]}'
            url = f'https://openprescribing.net/analyse/#{highlight[1]}&{numerator[1]}&{denominator[1]}&selectedTab=summary'
            chart = (title, url)

            output = subprocess.check_output(['phantomjs', 'show-api-calls.js', url])

            for line in output.decode('utf8').splitlines() :
                if 'https://openprescribing.net/api/1.0/' not in line:
                    continue
                assert '/?format=json&' in line
                chart_to_api_calls[chart].append(line)
                api_call_to_charts[line].append(chart)


for chart, api_calls in chart_to_api_calls.items():
    title, url = chart
    print(f'* [{title}]({url})')

    for api_call in api_calls:
        view_name = api_call.split('/')[-2]
        qs = api_call.split('/?format=json&')[-1]
        print(f'   * [{view_name}]({api_call})')
        for kv in sorted(qs.split('&')):
            k, v = kv.split('=')
            print(f'     * {k}: {v}')

print()
print()
print()

for api_call, charts in sorted(api_call_to_charts.items()):
    path = api_call.split('1.0/')[1]
    print(f'* [{path}]({api_call})')
    for chart in charts:
        title, url = chart
        print(f'  * [{title}]({url})')
```