**CHECK_ASCII_VIZ_OUTPUT** - Tests some basic facts about the ASCII output. This test could be improved.

**CHECK_CHECKPOINT** - tests that a checkpoint happened at the requested delay in seconds (+/- margin)

**CHECK_EMPTY_FILES** - The file listed should be empty

**CHECK_EXIT_CODE** - Test for the specified exit code (e.g. 0 or 1)

**CHECK_EXPRESSIONS** - 

**CHECK_LEGACY_VOL_OUTPUT**

**CHECK_NONEMPTY_FILES** - The file listed should be non-empty

**CHECK_SUCCESS** - MCell runs without returning an error

**CHECK_TRIGGERS**

**COMPARE_COUNTS**

**COUNT_CONSTRAINTS**

**COUNT_EQUILIBRIUM** - tests that each column of the parsed data is greater or equal than CountMinimum and smaller or equal than CountMaximum.

**COUNT_MINMAX** - tests that each column of the parsed data is larger equal than CountMinimum and smaller equal than CountMaximum.

**COUNT_RATES**

checks that the average reaction rates match the provided means and tolerances. The rates are computed as *rate = instantaneous_count/(time_now - baseTime)* 
and then averages across the interval maxTime - minTime

**DIFF_FILE_CONTENT** - The file should be different than a reference file

**FILE_MATCH_PATTERN** - The file should match a specified pattern

**POSITIVE_COUNTS** - The reaction data should list positive values for every count

**POSITIVE_OR_ZERO_COUNTS** - The reaction data should list zeros or positive values for every count

**ZERO_COUNTS** - The reaction data should list zeros for every count
