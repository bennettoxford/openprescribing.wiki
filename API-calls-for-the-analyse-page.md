Here's a list of the API calls that get made when showing different charts on the analyse page:

* [cerazette vs nothing, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=nothing
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg
* [cerazette vs nothing, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=nothing
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg
* [cerazette vs nothing, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=nothing&org=11M
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,
* [cerazette vs nothing, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=nothing&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=nothing&org=11M
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,
* [cerazette vs desogestrel, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg
* [cerazette vs desogestrel, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg
* [cerazette vs desogestrel, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0&org=11M
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,
* [cerazette vs desogestrel, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denomIds=0703021Q0&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0,
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0&org=11M
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,
* [cerazette vs total list size, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=total_list_size
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg
* [cerazette vs total list size, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=total_list_size
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg
* [cerazette vs total list size, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=total_list_size&org=11M
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,
* [cerazette vs total list size, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=total_list_size&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=total_list_size&org=11M
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,
* [cerazette vs STAR-PUs, highlighting nothing](https://openprescribing.net/analyse/#org=CCG&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=star_pu.oral_antibacterials_item
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg
* [cerazette vs STAR-PUs, highlighting a CCG](https://openprescribing.net/analyse/#org=CCG&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_ccg/?format=json&code=0703021Q0BB
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=ccg&keys=star_pu.oral_antibacterials_item
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=ccg
* [cerazette vs STAR-PUs, highlighting practices in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=11M&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=11M,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=star_pu.oral_antibacterials_item&org=11M
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,
* [cerazette vs STAR-PUs, highlighting one practice in a CCG](https://openprescribing.net/analyse/#org=practice&orgIds=L84613&numIds=0703021Q0BB&denom=star_pu.oral_antibacterials_item&selectedTab=summary)
   * https://openprescribing.net/api/1.0/org_code/?format=json&exact=true&q=L84613,
   * https://openprescribing.net/api/1.0/bnf_code/?format=json&exact=true&q=0703021Q0BB,
   * https://openprescribing.net/api/1.0/spending_by_practice/?format=json&code=0703021Q0BB&org=11M
   * https://openprescribing.net/api/1.0/org_details/?format=json&org_type=practice&keys=star_pu.oral_antibacterials_item&org=11M
   * https://openprescribing.net/api/1.0/org_location/?format=json&org_type=practice&q=11M,

This was generated with the following:

```
import subprocess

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

pages = {}

for numerator in numerators:
    for denominator in denominators:
        for highlight in highlights:
            title = f'{numerator[0]} vs {denominator[0]}, highlighting {highlight[0]}'
            url = f'https://openprescribing.net/analyse/#{highlight[1]}&{numerator[1]}&{denominator[1]}&selectedTab=summary'
            print(f'* [{title}]({url})')

            output = subprocess.check_output(['phantomjs', 'show-api-calls.js', url])
            api_calls = output.decode('utf8').splitlines()

            for call in api_calls:
                print(f'   * {call}')
```