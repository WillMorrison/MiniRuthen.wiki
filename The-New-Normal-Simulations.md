This page describes the various runs to be done 

# Branches

To capture the changes to economic parameters in `world.py` and allow easy switching between them, several git branches have been set up. These are named as follows:
 - `ympe`: Earnings capacity is YMPE, return rate is 5%
 - `halfympe`: Earnings capacity is YMPE/2, return rate is 5%
 - `twiceympe`: Earnings capacity is YMPE*2, return rate is 5%

# Consumption Validation

There will be three runs done for this, of one million lifetimes each. The `consumption_validation.args` file has been set up in each branch for this purpose. The Earth fitness function will be used.

```shell
git checkout <branch>
python3 mini_ruthen.py @consumption_validation.args @earth.args > consumption_validation_<branch>.csv
```