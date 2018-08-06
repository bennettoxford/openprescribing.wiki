## Motivation

This started by asking a couple of questions:
 1. How can we organise data on disk so that the things we want to query together are stored close together?
 2. How we can store things with minimal duplication so that the total amount of data we need to load is as small as possible?

In answer to question 1 I thought we could start by splitting the data by column (where column is one of: items, quantity, actual_cost, net_cost) because within a given numerator or denominator query we only every want to sum within a column, never across columns.

Within each column we can then sort the data by BNF code as we usually query only a small, approximately contiguous, subset of the full 80,000 codes. This is generally only a few hundred, although it can be as many as a couple of thousand (see appendix for the exact numbers).

Within each BNF code we then want to fetch data for every practice and every month, so we want all this data to live together in as compact a form as possible.

(Note: In all of the below I'm concentrating on calculating practice level numbers for a measure, on the assumption that this is the difficult case and that if we have the raw practice level numbers we can calculate CCG numbers relatively easily from these.)


## Idea

The idea I had was to store this data as a matrix with 60 columns (one for each month) and 16,000 rows (one for each practice). Thanks to numpy, Python is very fast at adding matrices, even quite large ones like this. However, because not every practice prescribes every item in the BNF every month, these matrices are quite sparse (I estimate a density of about 1%). Fortunately, scipy has various [sparse matrix](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csc_matrix.html) classes we can use which reduces memory requirements and speeds things up even further.

The question then becomes: how we do we store the data so we can get the relevant bits into a scipy sparse matrix as quickly as possible? This is where I remembered the quite nifty [pyarrow](https://arrow.apache.org/docs/python/) library. It has serialization/deserialization functions which are specifically designed for working with numpy arrays, and objects derived from them. These are extremely fast because they try, as far as possible, to just copy the underlying blocks of memory around without doing lots of expensive parsing and rebuilding. In fact, in the best case they don't even have to copy it: you just give them a buffer object and they can re-use the memory in place.

Pyarrow also contains classes for working with memory mapped files which means you don't even need to spend any time shifting data between the kernel and Python: you can just take a blob of memory sitting in the OS's page cache and ask Python to use it as a numpy array and add it to some other numpy array.

Putting this all together, we have a data structure that looks something like this: for each column (items, quantity etc) we have a file on disk. For each BNF code we have a blob of data sitting within that file which represents the value for each practice at each month. We have a smallish index which tells us, for each BNF code, where in the file the corresponding blob lives. To sum, say, all items for BNF prefix "0212000" we look up all the matching blobs in the index, ask pyarrow to deserialize them for us and ask numpy to add them up. Dividing the numerator by the denominator and sorting the results to generate the deciles can likewise be done in numpy, which is also very fast (and I think a lot easier than the equivalent in SQL).


## Performance

I've done some rough prototyping of this system and measured performance using what I had available which was a year's worth of prescribing data which I replicated 5 times to represent a full data set. I've also tested with randomly generated data to make sure that we weren't getting unrealistic performance because of the duplicated data. (There's no compression involved so this shouldn't be any issue, but I thought it was worth checking.)

Based on this, I think we'd end up with an on-disk database size of around 50GB. Querying an average sized measure (a few hundred BNF codes) takes 300-400ms. Querying one of the larger measures (2,500 codes) takes about 2.5s. The pathologically worst case measure that I created, which was average quantity per item over all BNF codes, took about 45s. As this involves summing over every single data point for two columns I'd hope this would be close to an upper bound for how long any measure would take.


## Comments

Hopefully this wasn't a complete waste of time. I think the performance is quite impressive, but it does sort of involve writing our own custom database which has its downsides. One thing Seb and I briefly discussed was some kind of hybrid approach where we store the raw data in a more traditional form but concentrate on getting it out and into a numpy matrix as quickly as possible and then do the rest of the manipulation in Python where we can avoid lots of Heath Robinson SQL.


## Appendix: how many BNF codes for each measure?

```
┌────────────────────────────┬───────────┬─────────────┐
│          measure           │ numerator │ denominator │
├────────────────────────────┼───────────┼─────────────┤
│ ace                        │        46 │          86 │
│ arb                        │        38 │          60 │
│ ciclosporin                │        41 │          97 │
│ coproxamol                 │         8 │           ¤ │
│ desogestrel                │         8 │           9 │
│ diltiazem                  │        21 │          94 │
│ dipyridamole               │        47 │          68 │
│ doacs                      │        26 │          63 │
│ fungal                     │        12 │           ¤ │
│ glaucoma                   │       115 │         349 │
│ glutenfree                 │      1506 │           ¤ │
│ icsdose                    │        52 │         303 │
│ keppra                     │         4 │          12 │
│ ktt12_diabetes_insulin     │        24 │         111 │
│ ktt13_nsaids_ibuprofen     │       551 │         829 │
│ ktt3_lipid_modifying_drugs │       110 │         278 │
│ ktt9_antibiotics           │      2391 │           ¤ │
│ ktt9_cephalosporins        │       352 │        1476 │
│ ktt9_uti_antibiotics       │        19 │          19 │
│ lpcoprox                   │         8 │           ¤ │
│ lpdosulepin                │        56 │           ¤ │
│ lpdoxazosin                │        14 │           ¤ │
│ lpfentanylir               │        73 │           ¤ │
│ lpglucosamine              │       130 │           ¤ │
│ lphomeopathy               │         2 │           ¤ │
│ lplidocaine                │         3 │           ¤ │
│ lpliothyronine             │        32 │           ¤ │
│ lplutein                   │        21 │           ¤ │
│ lpomega3                   │        16 │           ¤ │
│ lpoxycodone                │         9 │           ¤ │
│ lpperindopril              │         8 │           ¤ │
│ lprubefacients             │       210 │           ¤ │
│ lptadalafil                │         4 │           ¤ │
│ lptramadolpara             │         4 │           ¤ │
│ lptravelvacs               │        77 │           ¤ │
│ lptrimipramine             │        15 │           ¤ │
│ lpzomnibus                 │         ¤ │           ¤ │
│ lyrica                     │         9 │          58 │
│ methotrexate               │         4 │           7 │
│ nebivolol                  │         1 │           5 │
│ opioidome                  │         ¤ │           ¤ │
│ opioidper1000              │       154 │           ¤ │
│ opioidspercent             │       154 │         313 │
│ ppidose                    │        49 │          71 │
│ ppi                        │        28 │          49 │
│ pregabalin                 │        58 │           ¤ │
│ pregabalinmg               │         ¤ │           ¤ │
│ quetiapine                 │        56 │          66 │
│ saba                       │        89 │         384 │
│ sildenafil                 │       342 │         345 │
│ silver                     │       203 │        4639 │
│ solublepara                │        11 │          56 │
│ statinintensity            │        97 │         115 │
│ statins                    │        28 │          45 │
│ tamoxifen                  │        33 │           ¤ │
│ tramadol                   │       117 │         118 │
│ trimethoprim               │        34 │         108 │
│ vitb                       │        15 │          26 │
└────────────────────────────┴───────────┴─────────────┘
``` 