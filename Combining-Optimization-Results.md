To create the figures required for the New Normal paper, outputs from multiple optimization runs need to be combined together. To make this easier, there are two scripts, `combine.py` and `combine_baw.py`. The following commands demonstrate their use, assuming the file naming conventions are followed.

# Figure 3
The fitness histogram for Earth at YMPE.

```shell
python3 combine.py results/opt_ympe_earth* > results/fig3.csv
```

# Figure 4
The box and whisker plot for Earth at YMPE.

```shell
python3 combine.py --extract_strategies --transpose results/opt_ympe_earth* > results/fig4.csv
```

# Figure 5
The comparative box and whisker plot. The following command line can be extended with more columns in the form opt_<branch>_<personality> as desired.

```shell
python3 combine_baw.py results/ opt_ympe_earth opt_ympe_air opt_ympe_fire opt_ympe_water > results/fig5.csv
```

# Figure 6
Twinned histogram of savings fractions. Creating this figure will require some additional manipulation of the CSV files to extract the savings rates and place them side by side.

```shell
python3 combine.py --extract_strategies --transpose results/opt_ympe_earth* > results/fig6a.csv
python3 combine.py --extract_strategies --transpose results/opt_ympe_newnormal_earth* > results/fig6b.csv
```