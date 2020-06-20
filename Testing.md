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
The Sudoku solver output is tested to see if it complies with the following Sudoku rules
1) There are nine 3x3 matrices in Sudoku game
2) The 3x3 matrix within the Sudoku puzzle can only occupy numbers from 1 to 9 and no duplicate number is allowed to occupy with in the 3x3 matrices.
3) Each column of the puzzle can only occupy numbers from 1 to 9 and no duplicate numbers are allowed with in each column.
4) Each row of the puzzle can only occupy numbers from 1 to 9 and no duplicate numbers are allowed with in each row.
 
Using the following functions the above rules are tested against the Solver output to see for correctness.
The result of the test is written to log file.
This function extracts the 3x3 values from the solver output tests if the 3x3 comply with the Sudoku rules 
### void extract_3x3(int solver[ROWS][COLS], FILE *fp, int tester[ROWS]) ###
`@param [in] solver[ROWS][COLS] contains the solver 2D array output values.`
`@param[in] FILE *fp is the file pointer to write the test results to a log file located at /test/log.`
`@param[out] tester[ROWS] contains either the row, or columns or the 3x3 solver output values.`

This function extracts columns data and tests the columns of the solver output to see if it comply with the Sudoku rules
### void extract_columns(int solver [ROWS][COLS], FILE *fp, int tester [ROWS]) ### 
`@param[in] solver[ROWS][COLS] contains the solver output values.`
`@param[in] FILE *fp is the file pointer to write the test results to a log file located at /test/log.`
`@param[out] tester[ROWS] contains either the row, or columns or the 3x3 solver output data.`

This function extracts rows data and tests the rows of the solver output to see if it comply with the Sudoku rules
### void extract_rows(int solver [ROWS][COLS], FILE *fp, int tester[ROWS]) ###
`@param[in] solver[ROWS][COLS] contains the solver output values.`
`@param[in] FILE *fp is the file pointer to write the test results to a log file located at /test/log.`
`@param[out] tester[ROWS] contains either the row, or columns or the 3x3 solver output data.`

Helper function, it sorts the 3x3, column, or row solver output values and test them if they pass the Sudoku rules
### _Bool sort_array_and_test(int tester[ROWS]) ###
`@param[in] tester[ROWS] contains either the row, columns or the 3x3 solver output values.`
`@param[out] _Bool is used to check if there are duplicate values in either row, column or the 3x3 solver output, if there are duplicates it returns false otherwise true.`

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

### `void create_sudoku_file(int sudoku[][9], char* sudoku_type, int diff_lvl, int output_count)` ### 
1. Function  
```
/**  
 *  Creates a Sudoku file for the output_sudoku() function. 
 *    
 *  @param[in] sudoku The Sudoku with the data inside.  
 *  @param[in] sudoku_type The Sudoku type chosen by the user.  
 *  @param[in] diff_lvl The difficulty level of the Sudoku.  
 *  @param[in] output_count The current number of times a Sudoku pair has been created.  
 */  
void create_sudoku_file(int sudoku[][9], char* sudoku_type, int diff_lvl, int output_count)
```  

2. Preconditions
   1. int sudoku[][9]:
      1. The 2D array must of size 9 x 9.
      2. Each element of the array must be an int value between 0 and 9 inclusively.
   2. char* sudoku_type:  
      Must be a string that is no longer than seven (7) characters.
   3. int diff_lvl:  
      Must be an int value between 0 and 3 inclusively.
   4. int output_count:  
      Must be an int value that can occupy three bytes if turned into a string. In other words, the value must be less than 1000 or greater than -999;

3. Postconditions
   1. A new folder must be created called “output” in the parent directory.
   2. A CSV file must be created in the “output” directory named “sudoku_(sudoku_type)_(diff_lvl)_(output_count).csv”
   3. The “diff_lvl” must be written according to the int value:
      * 0: easy
      * 1: normal
      * 2: hard
      *	3: very hard
   4. When opened using Microsoft Excel, the csv file must have 9x9 grid with a mix of whole numbers and empty spaces, and the numbers must be between 1 and 9 inclusively.

4. Testing Strategy
   1. Parameter: int sudoku[][9]
      1. Function call with sudoku as a 9x9 int array.  Expected result: The function will write all of the elements in the file. 
      2. Function call with sudoku as a 9x8 int array.  Expected result: The function will repeat the first elements of the next row on the last column of the current row in the file.
      3. Function call with sudoku as a 8x9 int array.  Expected result: The function will write empty space on the last column in the file. 
      4. Function call with sudoku with elements that are between 1 and 9. Expected result: The function will write the character equivalent to the values. 
      5. Function call with sudoku with some elements that are -1. Expected result: The function will write the character ‘/’ where the -1 are supposed to be. 
      6. Function call with sudoku with some elements that are 10. Expected result: The function will write the character ‘:’ where the 10 are supposed to be. 

   2. Parameter: char *sudoku_type
      1. Function call with *sudoku_type with seven (7) characters. Expected result: The sudoku_type part of the file name will be written in full. 
      2. Function call with *sudoku_type with six (6) characters. Expected result: The sudoku_type part of the file name will be written in full.
      3. Function call with *sudoku_type with eight (8) characters. Expected result: The sudoku_type part of the file name will have the first seven (7) characters written.

   3. Parameter: int diff_lvl
      1. Function call with diff_lvl as value 0. Expected result: The diff_lvl part of the file name will be written as “easy”.
      2. Function call with diff_lvl as value 1. Expected result: The diff_lvl part of the file name will be written as “normal”.
      3. Function call with diff_lvl as value 2. Expected result: The diff_lvl part of the file name will be written as “hard”.
      4. Function call with diff_lvl as value 3. Expected result: The diff_lvl part of the file name will be written as “very hard”.
      5. Function call with diff_lvl as value -1. Expected result: The diff_lvl part of the file name will be written as “error”.
      6. Function call with diff_lvl as value 4. Expected result: The diff_lvl part of the file name will be written as “error”.

   4. Parameter: int output_count
      1. Function call with output_count as value 0. Expected result: The output_count part of the file name will be written as “0”.
      2. Function call with output_count as value 999. Expected result: The output_count part of the file name will be written as “999”.
      3. Function call with output_count as value -998. Expected result: The output_count part of the file name will be written as “-998”.
      4. Function call with output_count as value 1000. Expected result: This will create an error in the function.
      5. Function call with output_count as value -999. Expected result: This will create an error in the function.
 
### `void output_sudoku(int sudoku_solution[9][9], int sudoku_puzzle[9][9], int diff_lvl)` ### 
1. Function  
```
/**  
 *  Creates the two Sudoku CSV files for the Sudoku Puzzle and Solution in an ../output folder. 
 *   
 *  @param[in] sudoku_solution The Sudoku Solution that will be created.  
 *  @param[in] sudoku_puzzle The Sudoku Puzzle that will be created.  
 *  @param[in] diff_lvl The difficulty level of the Sudoku Puzzle.  
 */  
void output_sudoku(int sudoku_solution[9][9], int sudoku_puzzle[9][9], int diff_lvl)
```  

2. Preconditions
   1. int sudoku_solution[9][9]:
      1. The 2D array must of size 9 x 9.
      2. Each element of the array must be an int value between 1 and 9 inclusively.
   2. int sudoku_puzzle[9][9]:
      1. The 2D array must of size 9 x 9.
      2. Each element of the array must be an int value between 0 and 9 inclusively.
   3. int diff_lvl:  
      Must be an int value between 0 and 3 inclusively.

3. Postconditions
   1. A new folder must be created called “output” in the parent directory.
   2. Two CSV files must be created in the “output” directory named “sudoku_solution_(diff_lvl)_(output_count).csv” and “sudoku_puzzle_(diff_lvl)_(output_count).csv”
   3. The “diff_lvl” must be written according to the int value:
      * 0: easy
      * 1: normal
      * 2: hard
      *	3: very hard
   4. When opened using Microsoft Excel, the CSV files must have 9x9 grid with a mix of whole numbers in the sudoku Solution while Sudoku Puzzle will have a mix of whole numbers and empty spaces, and the numbers must be between 1 and 9 inclusively.

4. Testing Strategy  
   Calling output_sudoku() multilple times  
      * The output_sudoku() will be called twice. Expected Result: Four files will be created named as such:
         * "sudoku_answer_"diff_lvl"_1.csv"
         * "sudoku_answer_"diff_lvl"_2.csv"         
         * "sudoku_puzzle_"diff_lvl"_1.csv"
         * "sudoku_puzzle_"diff_lvl"_2.csv"  