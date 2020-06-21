# Sudoku Generator Functions #

In this program, multiple functions were created to support the program. They are categorized in this document by the phase of the program.

## User's Input ##
To generate sudoku, there are 2 parameters that our program needs which should be entered by the user. This function will ask these parameters from the user to input the difficulty level for the sudoku and the number of sudokus that the user wants to generate. The difficulty level for the sudoku can be easy, medium, hard, very hard. The maximum number of sudokus that our program will allow the user to generate is set to 40.

Difficulty level:
Initially, the function asks the user to input the difficulty level as follows.

`Enter the difficulty level as(0,1,2,3):` <br/>
`Easy :     0` <br/>
`Medium:    1` <br/>
`Hard:      2` <br/>
`Very hard: 3` <br/>

The user can enter either 0,1,2 or 3 and the difficulty level is assigned as such.
Once the user enters a valid difficulty level, the program proceeds to ask the user for the number of sudokus that the user wants to generate which is as follows:

`Enter the number of sudokus that you want to generate between 1 to 40:`<br/>

Once the user enters the valid sudokus, which is between 1 to 40 in this case, the function prints the difficulty level and the number of sudokus that the user has entered and returns these values for further processing in the function.

WARNING:<br/>
There are two things that the user has to follow to successfully generate the sudokus.<br/>
1. The function will not allow the user to enter any characters, strings, symbols, float values, etc.<br/>
2. The user will have only 5 attempts each to enter the correct values for difficulty level and the number of sudokus. Once the user reaches this limit, the program exits by printing:<br/>
 `.....You have reached maximum attempts.......`<br/>

Algorithm:<br/>
1. The function asks the user for difficulty level.
2. It checks whether the entered value is correct or not by checking for the predefined conditions.
3. If not it clears the input buffer and asks to enter the input again.
4. If the entered value is correct, it asks the user to enter the number of sudokus that the user wants to generate and checks whether the entered value is between the range(1 to 40). 
5. If not it clears the input buffer and asks to enter the input again.
6. If it's correct, the program prints the difficulty level and the number of sudokus that the user has entered.

### `static inline void clear_input_buffer()` ###
This function removes surplus characters or symbols from the input buffer. Otherwise, if restricted symbols or characters have been entered during the call to fgets(), the surplus characters (after MAX_DIGITS chars) remain in the input buffer and will be wrongly accepted as input on the next iteration of the loop.

### `void input_sudoku(int *diff_level,int *no_sudoku)` ###
This function asks the user to enter the difficulty level and number of sudokus that the user wants to generate. It checks whether the entered input is in the specified range. If not it clears the input buffer by using the function clear_input_buffer() and prints an error message and asks the user to enter the value again. It gives 5 chances to enter the correct value. If the user doesn't enter the correct value in any of these 5 times, the program exits by printing that you have reached maximum attempts.<br/> 

`@param[out] diff_level` The difficulty level that is entered by the user. <br/>
`@param[out] no_sudoku` The difficulty level that is entered by the user.<br/>
 

## Generate Sudoku Template ##
To generate a sudoku a pre-defined template is needed so that we can rearrange that template to generate different patterns and also to preserve the initial template, we defined it in a separate function so that one can call to any function whenever it is needed. So this function defines a sudoku template that is used by the further functions in the program.
 
### `void generate_sudoku_template(int sudoku_temp [9][9])` ###
This function assigns a variable sudoku_temp[9][9] with a matrix that consists of 9 rows and 9 columns. Each row and column consists of numbers from 1 to 9 without repetition and the sum of all the numbers in any row, column and 3X3 matrix will be equal to 45.

`@param[out] sudoku_temp` Returns the defined matrix in the function generate_sudoku_template.c <br/>

## Rearrange Sudoku Rows and Columns ##
After the pre-defined sudoku template is generated, it will be used to generate different patterns of sudoku by the use of "step-by-step randomization". This function is to take the pre-defined sudoku template , adds the random technique and outputs the different randomized patterns of sudoku.
 
Algorithm: <br/>
1. Firstly, four numbers in each row of the sudoku template are randomly selected and swapped between them.
2. Rows are selected in the combination of three [1,2,3 (1st set), 4,5,6  (2nd set), 7,8,9 (3rd set)] and does the random swapping in each set consecutively. 
3. Similarly, the same type of randomization is followed by the column swapping in each of the three column sets.
4. After successful rearrangement, 3 column groups of size 9x3 are interchanged randomly.
5. Finally, random swapping of the 3 row groups of size 3x9. <br/>
### `void rearrange_cols_rows(int sudoku_template[][9], int rearranged_sudoku[][9])` ###
This function generates different sudoku patterns.

`@param[in] sudoku_template[][9]` This parameter is the pre-defined sudoku template. <br/>
`@param[in] rearranged_sudoku[][9]` This parameter is the updated randomized sudoku template. <br/>

### `int choose_number(int rangelow, int rangehigh)` ###
This function is the base for the random process. It has two input parameters, rangelow and rangehigh. This function will return any random value between any integer range provided. 

`@param[in] rangelow` This parameter determines the lowest number in the range. <br/>
`@param[in] rangehigh` This parameter determines the highest number in the range. <br/>
`@return` This function returns a number between rangelow and rangehigh.

### `void swap(int table[][9])` ###
The swap function is used to interchange any 4 randomly selected numbers in each row. As stated in sudoku, it is of [1,9] values in each row. This function calls the choose_number function to select 4 values in the range [1,9] randomly in each row and interchange them. If two or more numbers selected are identical, it will continue to call the choose_number function until it get the 4 different values.
  
`@param[in] table[][9]` This parameter updates the sudoku template after successful swapping of the values. <br/>

### `void change_columns(int col_matrix[][9], int p, int q, int r)` ###
This function takes the col_matrix (updated swapped sudoku template) and randomly interchange the columns p,q,r as stated in the algorithm. p,q,r refers to three columns of column sets [1,2,3 (1st set), 4,5,6(2nd set), 7,8,9 (3rd set)]. This function calls the choose_number function to randomly select the columns in a column set and interchange them in the order it received. If two or more column numbers are identical, then it repeats the process until it get the <br/>3 different column numbers.

`param[in] col_matrix[][9]` Updates the sudoku template after the rearrangement of the columns combinations consecutively. <br/>
`@param[in] p` This parameter is used to take the values of the column number.<br/>
`@param[in] q` This paramter is used to take the values of the consecutive column number after the pth column.<br/>
`@param[in] r` This parameter is used to take the values of the consecutive column number after the qth column.<br/>

### `void change_rows(int row_matrix[][9], int x, int y, int z)` ###
This function takes the row_matrix (updated sudoku template after the columns combinations interchange) and randomly interchange the rows x,y,z as stated in the algorithm. x,y,z refers to three rows of row sets <br/>[1,2,3 (1st set), 4,5,6(2nd set), 7,8,9 (3rd set)]. This function calls the choose_number function to randomly select the rows in a row set and interchange them in the order it received. If two or more row numbers are identical, then it repeats the process until it get the <br/>3 different row numbers.

`param[in] row_matrix[][9]` Updates the sudoku template after the rearrangement of the rows combinations consecutively. <br/>
`@param[in] x` This parameter is used to take the values of the row number.<br/>
`@param[in] y` This paramter is used to take the values of the consecutive row number after the xth column.<br/>
`@param[in] z` This parameter is used to take the values of the consecutive row number after the yth column.<br/>

### `void col_groups(int column_group[][9], int b_1[9][3], int b_2[9][3], int b_3[9][3])` ###
The col_groups function takes the column_group(updated sudoku template after rows and columns interchangement). This function creates 3 column groups which are 9x3 size copies of the column_group (9x9 size). It calls the choose_number function to get different combinations of column group identities. It updates the column_group in the order it received the column group identities. If two or more column group ids are same, then it repeat the process until it gets different column group ids. 
 
`@param[in] column_group[][9]` Updates the sudoku template after the rearrangement of 3 column groups (9x3 size). <br/>
`@param[in] b_1[9][3]` This parameter copies the first 9x3 size of sudoku template and overwrite it's values. <br/>
`@param[in] b_2[9][3]` This parameter copies the second 9x3 size of sudoku template and overwrite it's values. <br/>
`@param[in] b_3[9][3]` This parameter copies the third 9x3 size of sudoku template and overwrite it's values.

### `void row_groups(int r_group[][9], int c_1[3][9], int c_2[3][9], int c_3[3][9])` ###
The row_groups function takes the r_group (updated sudoku template after the column group rearrangement). This function creates 3 row groups which are 3x9 size copies of the r_group (9x9 size). It calls the choose_number function to get different combinations of row group identities. It updates the r_group, in the order it received the row group identities. If two or more row group ids are same, then it repeat the process until it gets different row group ids. 
 
`@param[in] r_group[][9]` Updates the sudoku template after the rearrangement of 3 row groups (3x9 size). <br/>
 `@param[in] c_1[3][9]` This parameter copies the first 3x9 size of sudoku template and overwrite it's values. <br/>
 `@param[in] c_1[3][9]` This parameter copies the second 3x9 size of sudoku template and overwrite it's values.<br/>
 `@param[in] c_1[3][9]` This parameter copies the third 3x9 size of sudoku template and overwrite it's values.<br/>

## Test Sudoku Rules ##
After the sudoku has been rearranged in the above function, it is always recommended to check the output whether it meets all the sudoku rules or not. So, this function checks the rearranged sudoku for any errors, and if any found the function erases the incorrect sudoku and redirects the program to generate another sudoku.

Algorithm: <br/>
1. According to the sudoku rules each row, column and 3X3 should have all the numbers from 1 to 9. The function checks all the rows, columns, and 3X3 matrix for any repeated values.
2. If it finds any repeated value, it erases the incorrect sudoku and redirects the program to generate another sudoku. If not it proceeds for further testing scenarios. 
3. According to sudoku rules sum of any row, column and 3X3 should be equal to 45. The function calculates the sum of each row, column, and 3X3.
4. If it finds any violation, it erases the incorrect sudoku and redirects the program to generate another sudoku. If not it returns a bool value stating that the rearranged sudoku met all the sudoku rules and proceeds for masking.  
### `_Bool test_sudoku_rules(int rearranged_sudoku[][9])` ###
This function checks for all the sudoku rules that are mentioned above.

`@param [in] rearranged_sudoku` The output of the function rearrange_cols_rows.c <br/>

`@return` TRUE if the sudoku has met all the rules, FALSE if it hasn't met all the rules.  <br/>

### `_Bool test_rows(int rearranged_sudoku[][9], int a[9])` ###
The function checks all the rules for the rows. First, it checks whether each row has all the elements from 1 to 9. Secondly, it checks whether the sum of elements of each row is equal to 45. If any violations will return a bool value of False, and True if it meets all the rules.

`@param [in] rearranged_sudoku` The output of the function rearrange_cols_rows.c <br/>
`@param [out] a` For the deletion of the element from the list. <br/>

`@return` TRUE if the sudoku has met all the rules, FALSE if it hasn't met all the rules. <br/>

### `_Bool test_cols(int rearranged_sudoku[][9], int a[9])` ###
The function checks all the rules for the columns. First, it checks whether each column has all the elements from 1 to 9. Secondly, it checks whether the sum of elements of each column is equal to 45. If any violations will return a bool value of False, and True if it meets all the rules.

`@param [in] rearranged_sudoku` The output of the function rearrange_cols_rows.c <br/>
`@param [out] a` For the deletion of the element from the list. <br/>

`@return` TRUE if the sudoku has met all the rules, FALSE if it hasn't met all the rules. <br/>

### `_Bool test_3X3(int rearranged_sudoku[][9], int a[9])` ###
The function checks all the rules for the 3X3 matrices. First, it checks whether each 3X3 matrix has all the elements from 1 to 9. Secondly, it checks whether the sum of elements of each 3X3 matrix is equal to 45. If any violations will return a bool value of False, and True if it meets all the rules.

`@param [in] rearranged_sudoku` The output of the function rearrange_cols_rows.c <br/>
`@param [out] a` For the deletion of the element from the list. <br/>

`@return` TRUE if the sudoku has met all the rules, FALSE if it hasn't met all the rules. <br/>

### `void delete_1(int check, int a[9])`###
This function will delete a value from the list when given an input value that has to be deleted and returns an updated list after deletion.

`@param [in] check` Element to be deleted. <br/>
`@param [out] a` Returns the list after deleting of the element from the list. <br/>

## Apply Masking Pattern ##
In order to create Sudoku puzzle numbers are masked (initialized to zero) based on the difficulty level. The difficulty levels are categorized as easy, medium, hard, and very hard, where 40, 34, 28, 24 numbers are only shown on the Sudoku game, conversely 41, 47, 53 and 57 numbers masked respectively.

Algorithm: <br/>
Function apply_mask creates unique masks in turn creates a unique Sudoku game.  <br/>
The algorithm employs the following points <br/>
1) Sudoku game have a total of 81 cells,
2) apply_mask function generates random numbers between 1 to 81, 
3) The randomly generated numbers are used to represent cell locations of the puzzle,
4) The randomly generated cell location information is then used to map to the rearranged_sudoku array locations to mask numbers. 
### void apply_mask(int reassenged_sudoku[ROWS][COLS], int diff_level, int apply_mask[ROWS][COLS]) ###

`@param rearranged_sudoku [9][9], Array containing the rearranged Sudoku game`. <br/>
`@param diff_level, A number that dictates how many numbers should be shown on Sudoku game`. <br/>
`@param masked_sudoku [9][9], Array containing the puzzle after certain amount of numbers removed`. <br/>

## Apply Sudoku Solver ## 
In order to solve the Sudoku puzzle, backtracking was chosen as it provides a sure-fire way to solve it logicaly. Each Sudoku can be solved by assigning numbers to empty cells one by one. Before assigning a number, the program checks whether it is safe to assign in the cell. It also checks that the same number is not present in the cell's row, column and 3X3 subgrid as the cell. After checking for conflicts, the program assigns the number, and recursively checks whether this assignment leads to a solution or not. If the assignment doesn’t lead to a solution, then the program tries the next number for the current empty cell. And if none of the number (1 to 9) leads to a solution, the program returns false and prints no solution exists.

Algorithm:

1. Function checks after assigning the current if the grid has conflicts or not. Keeps the location of the cell by assigning it to an array. If any number has a frequency greater than 1 in the row, col or grid, return false. Else return true.
2. Create a recursive function which takes the Sudoku Puzzle with the new assigned cell.
3. Checks for any empty location. If present then assign a number from 1 to 9, check if assigning the number to current index creates a conflict or not. If no conflict, then recursively call the function for all safe cases from 1 to 9. 
4. If there is no unassigned location left i the Sudoku, then return true.


### `_Bool solver_sudoku(int [ROWS][COLS], int [ROWS][COLS])` ###
This function takes in a Sudoku puzzle and verifies if the Sudoku puzzle is solvable. It begins by copying the Sudoku Puzzle into a temporary 2D int array which can be called a temporary Sudoku. The temporary sudoku is then used as a parameter to the function apply_solver(). The return of the function apply_solver() will either return TRUE if it is solvable. If the temporary sudoku puzzle is not solvable, then the function will return FALSE and print a message saying "No solution exists for this puzzle."
 
The reason for copying the Sudoku Puzzle is that the function apply_solver() modifies the parameter as the sudoku gets solved. It is important that the sudoku_puzzle does not get modified as it will be used further on in the program to write its data in a file, including the empty spaces. As such, a copy is needed to solve the Sudoku Puzzle. 

`@param[in] sudoku_puzzle[9][9]` The Sudoku Puzzle to be verified.  
`@param[out] temp_sudoku[9][9]` The Sudoku Solution when solved.  

@return TRUE if it is solvable, FALSE if it is not.

### `_Bool apply_solver(int [ROWS][COLS])` ###
This function takes a partially filled Sudoku Puzzle and attempts to assign values to all EMPTY locations in such a way to meet the requirements for a Sudoku Solution (no conflict across rows, columns, and boxes).

First, it searches for an EMPTY slot in the Sudoku Puzzle by using the function find_next_empty(). If it can't find one, then the Sudoku Puzzle has been resolved, and the function will return TRUE. If it finds an EMPTY slot, then the function find_next_empty() will return FALSE and also return the row and column of that empty EMPTY slot.
 
Afterwards, it will verify each whole number between 1 and 9 inclusively and determine if there is a conflict with either the row, column or box related to that empty slot:
   * If there is no conflict, then the function will call itself to continue searching for the next EMPTY slot. This
       recursivity will end once all slots are no longer EMPTY and no slots conflicting with one another. 
   * If there is a conflict with one of the numbers, then it will move on to the next one until all numbers have been 
       used. Once all numbers are confirmed to be in conflict, then the function will return FALSE and return back to the 
       previous call of apply_solver(). 

`@param[in/out] sudoku_puzzle[9][9]` partial sudoku puzzle to be solved.

`@return` TRUE if the sudoku puzzle has been solved, FALSE if it can't be solved.
    
### `_Bool find_next_empty(int [ROWS][COLS], int [2])` ###
This function searches the sudoku_puzzle parameter in order to find a slot that is EMPTY. If found, the reference parameters row, col will be set with the location of the EMPTY slot and true is returned. If no EMPTY slots remain in the Sudoku Puzzle, then FALSE will be returned. 

`@param[in] sudoku_puzzle[9][9]` The Sudoku Puzzle to check for EMPTY slots.  
`@param[out] slot[2]` An array to store the location of the EMPTY slot.  

`@return` TRUE if an EMPTY slot is found, FALSE if not.

### `_Bool no_conflict(int [ROWS][COLS], int, int, int)` ###
This function checks if the number is already placed in either the row, the column, or the 3x3 box of the location.
 
The function uses three seperate functions where each function verifies a specific area of the Sudoku Puzzle (row, column or box). Each will return a _Bool value which indicates if the area is free of the requested number. 

If at least one of the areas have an instance of the number already in place, then the function no_conflict() will return FALSE. If none of the areas have the requested number, then the function will return TRUE.
 
`@param[in] sudoku_puzzle[9][9]` The Sudoku Puzzle to check for a conflict.  
`@param[in] row` The row of the location to check for conflict.  
`@param[in] col` The column of the location to check for conflict.  
`@param[in] num` The number that needs to be verified for conflict.  
 
`@return` Returns TRUE if the location is free to place the number, FALSE if it will create a conflict.

### `_Bool used_in_row( int [ROWS][COLS], int, int)` ###
This functions checks if the requested number is already in the row by simply verifying each individual column of the row.

`@param[in] sudoku_puzzle[9][9]` The Sudoku Puzzle to check in.  
`@param[in] row` The row to verify if the number is already there.  
`@param[in] num` The number that needs to be verified.  

`@return` Returns TRUE if the row has the number already there, FALSE if not.

### `_Bool used_in_col(int[ROWS][COLS], int, int)` ###
This functions checks if the requested number is already in the column by simply verifying each individual row of the column.

`@param[in] sudoku_puzzle[9][9]` The Sudoku Puzzle to check in.  
`@param[in] col` The column to verify if the number is already there.  
`@param[in] num` The number that needs to be verified.  

`@return` Returns TRUE if the column has the number already there, FALSE if not.

### `_Bool used_in_box(int[ROWS][COLS], int, int , int)` ###
This functions checks if the requested number is already in the 3x3 by simply verifying each individual slot in the box.

To determine which box the function needs to verify, the current row and column are needed to determine the starting point in the box. By dividing and multiplying the row and column by 3, the function can determine the starting point of the box verification.

`@param[in] sudoku_puzzle[9][9]` The Sudoku Puzzle to check in.  
`@param[in] row` The row of the current location.  
`@param[in] col` The column of the current location.  
`@param[in] num` The number that needs to be verified.  

`@return` Returns TRUE if the box has the number already there, FALSE if not.


## Write Sudoku Puzzle/Solution ##
Creating the Sudoku Puzzle and Solution files is a simple matter of writing the elements of the Sudoku arrays inside a valid file. Because the process of creating the Sudoku Puzzle file and Sudoku Solution file is the same for both, two functions are then needed: One function to create a single file, and one function to call the previously mentioned function twice.  

### `void output_sudoku(int [ROWS][COLS], int [ROWS][COLS], int)` ###
This function takes-in two sudoku grid (Sudoku Puzzle and Sudoku Solution) and calls on the function create_sudoku_file() to create a.CSV file for each Sudoku. It also creates the destination directory /output, in the event that the directory doesn't exist. 

The function also contains a static variable that allows it to count the number of times outpu_sudoku has been used. This value is used in the naming of the files in the function create_sudoku_file(). 
 
 `@param[in] sudoku_solution` The Sudoku Solution that will be created.  
 `@param[in] sudoku_puzzle` The Sudoku Puzzle that will be created.  
 `@param[in] diff_lvl` The difficulty level of the Sudoku Puzzle.  

### `void create_sudoku_file(int [ROWS][COLS], char*, int, int)` ###
This function takes-in an 9x9 array which represents a Sudoku grid (This can be either a Sudoku Puzzle or a Sudoku Solution). It will create a single CSV file in the ../output directory. The function will use three parameters to name the file:  
   * The Sudoku type (Puzzle or Solution);  
   * The difficulty level (easy, normal, hard, very hard);  
   * The current iteration of the Sudoku.  
 
Once the file name is made, the file itself is created and each element of the array is written on the file as a character. If the element is:
   * an int between 1 and 9, then the corresponding character between 1 and 9 will be written; and  
   * int 0, then ' ' will be written.  

Once it has gone through the entire array, the function will then close file stream and end the function.   

`@param[in] sudoku` The Sudoku with the data inside.  
`@param[in] sudoku_type` The Sudoku type chosen by the user.  
`@param[in] diff_lvl` The difficulty level of the Sudoku.  
`@param[in] output_count` The current number of times a Sudoku pair has been created.   
  