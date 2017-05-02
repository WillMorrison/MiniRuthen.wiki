This page describes the various runs to be done for The New Normal paper being presented in Turin.

# Branches

To capture the changes to economic parameters in `world.py` and allow easy switching between them, several git branches have been set up. These are named as follows:
 - `ympe`: Earnings capacity is YMPE, return rate is 5%
 - `halfympe`: Earnings capacity is YMPE/2, return rate is 5%
 - `twiceympe`: Earnings capacity is YMPE*2, return rate is 5%
 - `ympe_newnormal`: Earnings capacity is YMPE, return rate is 2.5%
 - `halfympe_newnormal`: Earnings capacity is YMPE/2, return rate is 2.5%
 - `twiceympe_newnormal`: Earnings capacity is YMPE*2, return rate is 2.5%

# Consumption Validation

There will be three runs done for this, of one million lifetimes each. The `consumption_validation.args` file has been set up in each branch for this purpose. The Earth fitness function will be used.

```shell
git checkout <branch> # e.g. git checkout ympe
python3 mini_ruthen.py @consumption_validation.args @earth.args > results/consumption_validation_<branch>.csv
```

# Optimizations

There are up to 24 sets of optimizations, each of 25 runs. These are made up of the combinations of 4 fitness functions, 3 earnings levels, and 2 return rates. Priority is given to doing the 8 sets of 25 runs at YMPE earnings level.

```shell
git checkout <branch> # e.g. git checkout ympe
for ff in earth air fire water; do for i in $(seq 1 25); do python3 mini_ruthen.py @optimize.args @${ff}.args > results/opt_<branch>_${ff}_${i}.csv; done; done
```