# Running MiniRuthen

MiniRuthen is a Python 3 script, and can be run with `python3 mini_ruthen.py --help` to get a listing of all the flags that are available.

## Basic Usage

### Strategy Parameters

To perform a single run of the model with a given strategy, run `python3 mini_ruthen.py <strategy parameters>` with the flags set appropriately. For example, to run the model with a savings rate of 0.2 and the other strategy parameters at their default values, you would use `python3 mini_ruthen.py --savings_rate=0.2`.

There are 14 strategy parameters:
* `--planned_retirement_age`
* `--savings_threshold`
* `--savings_rate`
* `--savings_rrsp_fraction`
* `--savings_tfsa_fraction`
* `--lico_target_fraction`
* `--working_period_drawdown_tfsa_fraction`
* `--working_period_drawdown_nonreg_fraction`
* `--oas_bridging_fraction`
* `--drawdown_ced_fraction`
* `--initial_cd_fraction`
* `--drawdown_preferred_rrsp_fraction`
* `--drawdown_preferred_tfsa_fraction`
* `--reinvestment_preference_tfsa_fraction`

### Other Flags

`--gender` is a flag to specify the type of person to simulate. It affects which actuarial tables are used. Specify either a value of 'm' or 'f'.

`--number` sets the number of lives to simulate in one run of the model.

`--disable_multiprocessing` will disable parallelization and only use one CPU, making a run take longer.

`--basic_run` will skip calculation of the validation outputs, making runs a bit faster, but reducing the output.

## Running Optimizations

MiniRuthen is a feasibility demonstration for automatic strategy optimization. To perform an optimization run, pass the `--optimize` flag. Other relevant flags are discussed below.

### Genetic Algorithm Parameters

`--max_generations` specifies the number of generations to run the genetic algorithm for. It is a positive integer.

`--population_size` is the number of candidate strategies that will be retained at each generation in the genetic algorithm. It should be a positive number.

### Strategy Parameter Bounds

Each strategy parameter has corresponding min and max bounds on the values it can take during an optimization run. This is so that some parameters can be constrained if desired, and also to keep parameters in reasonable ranges. For example, the strategy parameter bound flags corresponding to savings rate are `--savings_rate_min` and `--savings_rate_max`

### Fitness Function Weights

Fitness function weights control the fitness function used by MiniRuthen to determine which strategy is the best. All weights are real numbers and are 0 by default. MiniRuthen optimizes for higher fitness function outputs, so negative weights apply a penalty, while positive weights imply a desirable outcome.

* `--consumption_avg_lifetime`
* `--consumption_avg_working`
* `--consumption_avg_retired`
* `--consumption_avg_retired_pre_disability`
* `--consumption_discounted_lifetime`
* `--consumption_10pct_lifetime`
* `--consumption_20pct_lifetime`
* `--consumption_median_lifetime`
* `--consumption_10pct_retired`
* `--consumption_20pct_retired`
* `--consumption_median_retired`
* `--std_consumption_lifetime`
* `--std_consumption_working`
* `--std_consumption_retired`
* `--earnings_avg_late_working`
* `--fraction_persons_ruined`
* `--fraction_retirement_years_ruined`
* `--fraction_retirement_years_below_ympe`
* `--fraction_retirement_years_below_twice_ympe`
* `--fraction_retirees_receiving_gis`
* `--fraction_retirement_years_receiving_gis`
* `--average_benefits_gis`
* `--fraction_retirees_ever_below_lico`
* `--fraction_retirement_years_below_lico`
* `--average_lico_gap_working`
* `--average_lico_gap_retired`
* `--fraction_persons_with_withdrawals_below_retirement_assets`
* `--fraction_retirees_with_withdrawals_below_retirement_assets`
* `--average_lifetime_withdrawals_less_savings`
* `--consumption_avg_retirement_below_fraction_avg_working`
* `--average_distributable_estate`

## Flag Files

To save repeatedly typing the same set of flags, you can store them in a text file with one flag per line. You can then make MiniRuthen use your flag file by prefixing the name with @ on the command line. For example, if you want to use the flags from the `water.args` file, you could run `python3 mini_ruthen.py @water.args`. Flag files can be combined with other flags, and you can specify multiple flag files if you want.

## Multiple Runs

To do multiple runs one after the other and redirect the output to a series of CSV files, you can use a bash for loop, substituting the desired flags, filenames, and number of runs in the following command:

```sh
for i in $(seq 2 10); do time python3 mini_ruthen.py --arg=value @merry_christmas.args > bigrun$i.csv; done
```