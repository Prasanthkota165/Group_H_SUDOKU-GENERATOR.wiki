# Testing #

To verify if the functions of the Sudoku Generator are working properly, testing functions are created. Each testing is a applied on a portion of the program and return the result of the test in in log files located in the ".../Group_H_SUDOKU-GENERATOR/test/log" directory.

## Run Testing ##

1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: `make runalltest`
3. Results of the tests are located in the ".../Group_H_SUDOKU-GENERATOR/test/log" directory and are written in .log files.

## User Input Testing ##
### Run Testing ###
1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: `make testinput`
3. Type on the terminal: `make runtestinput`

### Pre Conditions ###
1. The input value for the difficulty level should be an integer and it should
range from 0 to 3 inclusive.
2. The input value for the number of sudokus should be an integer and it should
range from 1 to 40 inclusive.

### Post Conditions ###
1. The program should accept all the data types and data formats, but the
program proceeds only if it is an integer datatype.
2. The program should return the integer datatype values for difficulty level
and the number of sudokus.

### Testing Strategy ### 
The testing strategy works independently from the main source file which is `input_sudoku.c`. We cannot include the main source file for automated testing because the source function will contain `scanf()` functions in it and we cannot automate the testing in that case. So the same logic has been used in the source function that has been implemented in test function which is compatible with automated testing. The test function will test all the scenarios that are defined below.

1. It checks for any characters, strings, spaces and symbols, etc., and if
any entered should print an error message and should ask the user to input
the value again. 
2. The program should work for any length of the string entered and should print
an error message in that case and again ask for the input from the user.
3. If a user enters a value that is out of range, the program should display an
error stating that it is an invalid input and should specify guidelines on how
to enter the correct input.
4. After certain attempts of incorrect input values, the program should print a
message that the maximum allowed inputs exceeded and should finish.

### `_Bool input_sudoku_test(float a, float b,FILE *log)` ###
This function checks whether the input value entered is valid or not. If it is valid, it will print the valid input that has been entered. If not it will print a message that the invalid input has been entered.

`@param[in] a` The input value for difficulty level. <br/>
`@param[in] b` The input value for the number of sudokus. <br/>
`@param[in] *log` The log file where the test results and error messages will be stored. <br/>

## Generate Sudoku Template Testing ##
### Run Testing ###
1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: `make testsudokutemplate`
3. Type on the terminal: `make runtestsudokutemplate`

### Pre Conditions ###
1. The function should have a parameter sudoku_temp to store the sudoku template.

### Post Conditions ###
1. The function should return a 2D 9X9 matrix of type integer.
2. The function should print an error message if the sudoku template is not returned properly.

### Testing Strategy ###
Test 1: <br/>
The test function will call the main source file whether it can generate the sudoku template by passing a parameter to `generate_sudoku_template()`. <br/>
Expected output: The function should be able to print all the elements of the 2D array. <br/>

Test 2: <br/>
The testing function should print an error message if the sudoku template didn't return the 2D matrix properly.
Expected output: The function successfully returned the 2D array.
  

## Rearrange Sudoku Rows and Columns Testing ##
### Run Testing ###
1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: `make testrearrange`
3. Type on the terminal: `make runtestrearrange`

### Pre Conditions ###
1. The input parameter sudoku_template should not exceed the defined boundary conditions 9x9.
2. The values in each row/column/3x3 block of the 9x9 size sudoku_template should be in the range of [1,9].

### Post Conditions ###
1. After the rearrange_rows_cols function, the output parameter rearranged_sudoku should not have values beyond the boundaries 9x9.
2. The output parameter rearranged_sudoku should not be identical to the input parameter sudoku_template. <br/>

### Testing Strategy 
### `_Bool swap_values(int sudoku[][9],,FILE *log)` 

The function swap, defined in the rearrange_rows_cols function is the base to generate different combination of number patterns in the sudoku_template. This function swap_values test the rearrange_rows_cols, whether it actually swapping the randomly selected four different numbers in each row. If they are swapped accordingly, then swap_values return TRUE or else FALSE. It takes the declared sudoku[][9] and load it with the generate_sudoku_template function which gives the input to the rearrange_rows_cols function.

`@param[in] sudoku[][9]` This parameter is used as sudoku_template (input parameter to the rearrange_rows_cols). <br/> 
`@param[in] FILE *log` log location to write the test condition status. <br/>
### `_Bool beyond_boundary_1(int sudoku[][9],FILE *log)`
This function takes the sudoku[][9] declared and load it with the generate_sudoku_template function to make it as the input parameter to the rearrange_rows_cols. It test the sudoku_template boundary conditions. sudoku_template should not have values beyond the 9x9 boundaries. Because, the rearrange_rows_cols is reading only 9x9 size sudoku_template. If the boundary conditions are within 9x9, this function returns FALSE or else TRUE.

`@param[in] sudoku[][9]` This parameter is used as sudoku_template (input parameter to the rearrange_rows_cols). <br/>
`@param[in] FILE *log` log location to write the test condition status. <br/>
### `_Bool beyond_boundary_2(int rearranged_sudoku[][9],FILE *log)`
This function takes the rearranged_sudoku[][9] declared and calls the generate_sudoku_template to get the sudoku_template. Then, it pass the sudoku_template to rearrange_rows_cols for the actual output paramter rearranged_sudoku. It test the rearranged_sudoku boundary conditions. While rearranging the sudoku_template, the function rearrange_rows_cols should not make the sudoku_template to have values beyond the 9X9 boundaries. If it satisfies the boundary conditions, then it returns FALSE or else TRUE.

`@param[in] rearranged_sudoku[][9]` This parameter is used as actual rearranged_sudoku (output parameter to the rearrange_rows_cols). <br/>
`@param[in] FILE *log` log location to write the test condition status. <br/>
### `_Bool beyond_range_1(int sudoku[][9],FILE *log)`
This function takes the sudoku[][9] declared and load it with the generate_sudoku_template function to make it as the input parameter to the rearrange_rows_cols. It test the values of sudoku_template in each row should be in the range [1,9]. sudoku_template should not contain any garbage values in any row/column. If the condition is satisfied, this function returns FALSE or else TRUE.

`@param[in] sudoku[][9]` This parameter is used as sudoku_template (input parameter to the rearrange_rows_cols). <br/>
`@param[in] FILE *log` log location to write the test condition status. <br/>
### `_Bool beyond_range_2(int rearranged_sudoku[][9],FILE *log)`
This function takes the rearranged_sudoku[][9] declared and calls the generate_sudoku_template to get the sudoku_template. Then, it pass the sudoku_template to rearrange_rows_cols for the actual output paramter rearranged_sudoku. It test the rearranged_sudoku boundary conditions. It test the values of rearranged_sudoku in each row should be in the range [1,9]. rearranged_sudoku should not contain any garbage values in any row/column when rearranging the sudoku_template. If the condition satisifes, this function returns FALSE or else TRUE.

`@param[in] rearranged_sudoku[][9]` This parameter is used as actual rearranged_sudoku (output parameter to the rearrange_rows_cols). <br/>
`@param[in] FILE *log` log location to write the test condition status. <br/>
### `_Bool identical_sudokus(int sudoku[][9], int rearranged_sudoku[][9], FILE *log)`
This function takes the sudoku[][9] and load it with sudoku_template. Also, it takes rearranged_sudoku and make it as the actual output parameter of the rearrange_rows_cols. It test both the parameter whether they have identical values. If they have identical values, the rearrange_rows_cols didn't do any rearrangement to the sudoku_template. It the condition satisfies, this function returns FALSE, or else TRUE.

`@param[in] sudoku[][9]` This parameter is used as sudoku_template (input parameter to the rearrange_rows_cols). <br/>
`@param[in] rearranged_sudoku[][9]` This parameter is used as actual rearranged_sudoku (output parameter to the rearrange_rows_cols). <br/>
`@param[in] FILE *log` log location to write the test condition status. <br/>
## Test Sudoku Rules Testing ## 
### Run Testing ###
1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: `make testsudokutest`
3. Type on the terminal: `make runtestsudokutest`
### PRECONDITIONS ###
1. The parameter rearranged_sudoku should exist from the function rearrange_cols_rows.c
2. The parameter sudoku_temp should exist from the function generate_sudoku_template.c
### POSTCONDITIONS ###
1. The function should return a bool value.
2. The function should test all the rows, columns, and 3X3 for the sudoku rules.
### TESTING STRATEGY ###
### `_Bool testing_rows(int sudoku_temp[9][9],int rearranged_sudoku[9][9])` ###
The function should test all the rows for sudoku rules. Expected output: Return a bool value of true if it meets all the sudoku rules and false if there is an error.

### `_Bool testing_cols(int sudoku_temp[9][9],int rearranged_sudoku[9][9])` ###
The function should test all the columns for sudoku rules. Expected output: Return a bool value of true if it meets all the sudoku rules and false if there is an error.

`@param [in] sudoku_temp` Output sudoku template from the generate_sudoku_template.c
`@param [in] rearranged_sudoku` Output rearranged sudoku from the rearrange_cols_rows.c

`@return` True if it meets all the rules. False if there is an error.


### `_Bool testing_3X3(int sudoku_temp[9][9],int rearranged_sudoku[9][9])` ###
The function should test all the 3X3 matrices for sudoku rules. Expected output: Return a bool value of true if it meets all the sudoku rules and false if there is an error.

`@param [in] sudoku_temp` Output sudoku template from the generate_sudoku_template.c
`@param [in] rearranged_sudoku` Output rearranged sudoku from the rearrange_cols_rows.c

`@return` True if it meets all the rules. False if there is an error.

### `_Bool testing_main_test(int sudoku_temp[9][9],int rearranged_sudoku[9][9])` ###
The function should test all the rows, columns, and 3X3 matrices for sudoku rules. Expected output: Return a bool value of true if it meets all the sudoku rules and false if there is an error.

`@param [in] sudoku_temp` Output sudoku template from the generate_sudoku_template.c
`@param [in] rearranged_sudoku` Output rearranged sudoku from the rearrange_cols_rows.c

`@return` True if it meets all the rules. False if there is an error.

## Apply Mask Testing ##
### Run Testing ###
1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: `make testapplymask`
3. Type on the terminal: `make runtestapplymask`
### PRECONDITIONS ###
The size of the input array, rearranged_sudoku [9][9] need to 9x9. <br/>
The data type of the input array, rearranged_sudoku [9][9] need to be an integer. <br/>
All cells need to contain integer values from 1 to 9 only at the rearranged_sudoku [9][9] array. <br/>
Input diff_level value need to be either 0, 1, 2 or 3, and no other values are allowed. <br/>
The data type of the input diff_level need to be an integer.

### POSTCONDITIONS ###
The function must return a 9x9 2D array (masked_sudoku [9][9]), which contains masked cell locations as well as the non-masked numbers that need to be at the exact location as the original 9x9 2D input rearranged_sudoku [9][9] array. <br/>
The output required to meet the integrity of the Sudoku game rules. <br/>

• When the function receives 0 for diff_level input the function must mask 41 locations, and 40 numbers should only be shown on the Sudoku game.<br/>
• When the function receives 1 for diff_level input, the function must mask 47 locations, and 34 numbers should only be shown on the Sudoku game.<br/>
• When the function receives 2 for diff_level input, the function must mask 53 locations, and 28 numbers should only be shown on the Sudoku game.<br/>
• When the function receives 3 for diff_level input, the function must mask 57 locations, and 24 numbers should only be shown on the Sudoku game.

### TESTING STRATEGY ###
Unit testing was used. The following test cases were implemented:

### Negative Tests: ###
Check the function behavior when called with wrong diff_level values:<br/>
• When diff_level is an integer and diff_level less than 0 or diff_level greater than 3 not included.<br/>
• The expected outcome of the test is the program will compile but it should not produce an output, therefore the program should display a message and terminate gracefully.<br/>

Check the function behavior when called with wrong diff_level data type (other than int):<br/>
• When the diff_level data type is character, character array, float, or double.<br/>
• The expected outcome of the test is the program will compile but it will not produce the intended result, therefore the program should display a message and finish.<br/>

Check the function when called with wrong rearranged_sudoku [9][9] array sizes:<br/>
• When the rearranged_sudoku [9][9] array rows and columns sizes are not 9.<br/>
• The expected outcome of the test is that the program will compile, run, however there are cases where it will produce an erroneous output that violates the Sudoku rules, therefore the program should display a message and end gracefully.<br/>

Check the function when called with wrong rearranged_sudoku [9][9] array data values:<br/>
• When the rearranged_sudoku [9] [9] array data is not 1 to 9 inclusive.<br/>
• The expected outcome of the test is that the program will compile, run, and produce an output however the output violates the integrity of Sudoku game rules, therefore the program should display a message and terminate.<br/>

Check the function when called with wrong rearranged_sudoku [9][9] array data type:<br/>
• When the rearranged_sudoku [9] [9] array data type is character, character array, float, or double.<br/>
• The expected outcome of the test is the program will compile, run, and produce an erroneous output that violates the Sudoku rules, therefore the program should display a message and exit.<br/>

### Positive Tests: ###
Check the function when called with diff_level value of 0 and where rearranged_sudoku [9][9] array data type is int and have the proper rows and columns sizes of 9x9, as well as proper data values numbers 1 to 9 inclusive.<br/>
• The expected outcome 41 locations will be masked and only 40 numbers should be shown on the Sudoku game.<br/>

Check the function behavior when called with diff_level value of 1 and where rearranged_sudoku [9][9] array data type is int and have the proper rows and columns sizes that is 9x9, as well as proper data values numbers 1 to 9 inclusive<br/>
• The expected outcome 47 locations will be masked and only 34 numbers will be shown.<br/>

Check the function behavior when called with diff_level value of 2 and where rearranged_sudoku [9][9] array data type is int and have the proper rows and columns sizes that is 9x9, as well as proper data values numbers 1 to 9 inclusive <br/>
• The expected outcome 53 locations will be masked and only 28 numbers should be shown on the Sudoku game. <br/>

Check the function behavior when called with diff_level value of 3 and where rearranged_sudoku [9][9] array data type is int and have the proper rows and columns sizes that is 9x9, as well as proper data values numbers 1 to 9 inclusive <br/>
• The expected outcome of the function is 57 locations will be masked and only 24 numbers should be shown on the Sudoku game. <br/>

## Sudoku Solver Testing ##
### Run Testing ###
1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: `make testsolver`
3. Type on the terminal: `make runtestsolver`
### Description ###
The Sudoku solver output is tested to see if it complies with the following Sudoku rules <br/>
1) There are nine 3x3 matrices in Sudoku game <br/>
2) The 3x3 matrix within the Sudoku puzzle can only occupy numbers from 1 to 9 and no duplicate number is allowed to occupy with in the 3x3 matrices. <br/>
3) Each column of the puzzle can only occupy numbers from 1 to 9 and no duplicate numbers are allowed with in each column. <br/>
4) Each row of the puzzle can only occupy numbers from 1 to 9 and no duplicate numbers are allowed with in each row.<br/>
 
Using the following functions the above rules are tested against the Solver output to see for correctness.
The result of the test is written to log file. <br/>

The following function extracts the 3x3 solver output values and test to see if the solver result complies with the Sudoku rules. 
### void extract_3x3(int solver[ROWS][COLS], FILE *fp, int tester[ROWS]) ###
`@param [in] solver[ROWS][COLS] contains the solver 2D array output values.` <br/>
`@param[in] FILE *fp is the file pointer to write the test results to a log file located at /test/log.` <br/>
`@param[out] tester[ROWS] contains the 3x3 of the solver output.` <br/>

The following function extracts the columns of Sudoku output values and test to see if the solver result complies with the Sudoku rules.
### void extract_columns(int solver [ROWS][COLS], FILE *fp, int tester [ROWS]) ### 
`@param[in] solver[ROWS][COLS] contains the solver output values.` <br/>
`@param[in] FILE *fp is the file pointer to write the test results to a log file located at /test/log.` <br/>
`@param[out] tester[ROWS] contains the columns of the solver output.` <br/>

The following function extracts the rows of solver output and test to see if the solver result complies with the Sudoku rules.
### void extract_rows(int solver [ROWS][COLS], FILE *fp, int tester[ROWS]) ###
`@param[in] solver[ROWS][COLS] contains the solver output values.` <br/>
`@param[in] FILE *fp is the file pointer to write the test results to a log file located at /test/log.` <br/>
`@param[out] tester[ROWS] contains the row of the solver output.`<br/>

The following is a helper function, that sort and test the column, row or 3x3 solver output values to see if the solver result passes the Sudoku rules test.
### _Bool sort_array_and_test(int tester[ROWS]) ###
`@param[in] tester[ROWS] contains either the row, columns or the 3x3 solver output values.` <br/>
`@param[out] _Bool is used to check if there are duplicate values in either row, column or the 3x3 solver output, if there are duplicates it returns false otherwise true.` <br/>

## Write Sudoku Puzzle/Solution Testing ##
### Run Testing ###
1. On the terminal (Cygwin if using Windows), set your directory at ".../Group_H_SUDOKU-GENERATOR"
2. Type on the terminal: `make testoutput`
3. Type on the terminal: `make runtestoutput`
### Description ###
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