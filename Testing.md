# Testing #

To verify if the functions of the Sudoku Generator are working properly, testing functions are created. Each testing is a applied on a portion of the program and return the result of the test in in log files located in the ".../Group_H_SUDOKU-GENERATOR/test/log" directory.

## Run Testing ##

1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: make testall

## User Input Testing ##

## Generate Sudoku Template Testing ##

## Rearrange Sudoku Rows and Columns Testing ##

## Test Sudoku Rules Testing ## 

## Apply Masking Pattern Testing ##

## Apply Sudoku Solver Testing ##

## Write Sudoku Puzzle/Solution Testing ##
For this testing, the process mostly tests the create_sudoku_file() function. The reason why is that output_sudoku() sole purpose is to call create_sudoku_file() twice. If create_sudoku_file() passes the tests, then it stands to reason that output_sudoku() will also pass by virtue of inclusion. Below shows the distribution of tests:      

| Function | Parameter | # of Tests |
|---|---|---|  
| `create_sudoku_file()` | `int sudoku[][]` | 6 |  
| `create_sudoku_file()` | `int sudoku_type` | 3 |  
| `create_sudoku_file()` | `int diff_lvl` | 6 |  
| `create_sudoku_file()` | `int output_count` | 5 |  
| `output_sudoku()` | `int count` | 1 |  
||total|21| 
 
Table 1. Testing distribution of output_sudoku_test 

When testing begins, it will go through twenty-one different tests that verifies the limits of each function parameter. The total count of passed tests will be written in the "output_sudoku_result.log" located in the ".../test/log" directory. For each test that has failed, a message will be written in the log file to indicate which test that has failed. 

