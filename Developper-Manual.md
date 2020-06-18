# Developer Manual #
The developer manual explains some of the coding decisions by the programmers and gives some details on how to run testing of the program.

## Software Design ##

The design of the Sudoku Generator is based on an basic Sudoku Generator Algorithm proposed in the Software Design document. The algorithm goes like this:
1. Choose an already existing matrix, such as the one on Figure 1.

   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 
   |---|---|---|---|---|---|---|---|---| 
   | 4 | 5 | 6 | 7 | 8 | 9 | 1 | 2 | 3 | 
   | 7 | 8 | 9 | 1 | 2 | 3 | 4 | 5 | 6 | 
   | 2 | 3 | 1 | 5 | 6 | 4 | 8 | 9 | 7 | 
   | 5 | 6 | 4 | 8 | 9 | 7 | 2 | 3 | 1 | 
   | 8 | 9 | 7 | 2 | 3 | 1 | 5 | 6 | 4 | 
   | 3 | 1 | 2 | 6 | 4 | 5 | 9 | 7 | 8 | 
   | 6 | 4 | 5 | 9 | 7 | 8 | 3 | 1 | 2 | 
   | 9 | 7 | 8 | 3 | 1 | 2 | 6 | 4 | 5 | 

      Figure 1. Sudoku template

2. Randomly interchange the digits across the columns and rows, for example switch the “4”s with the “7”s.
3. Randomly rearrange rows:
    1. 1, 2 and 3 within themselves;
    2. 4, 5 and 6 within themselves; and
    3. 7, 8 and 9 within themselves.
4. Randomly rearrange columns:
    1. 1, 2 and 3 within themselves;
    2. 4, 5 and 6 within themselves; and
    3. 7, 8 and 9 within themselves.
5. Randomly rearrange in 3 column groups of size 9x3.
6. Randomly rearrange in 3 row groups of size 3x9.
7. Create a Masking Pattern by selecting a number of random locations, according to the difficulty level, out of 81 to show while hiding the rest of the Sudoku board.

## Requirements ##
To develop the program, certain requirements needed to be met to provide a functional user-friendly software. These requirements include:
- A user-input interface where the number of Sudoku requests and difficulty level can be entered;
   + The user can request a maximum of 40 Sudokus per software run; and 
   + The difficulty levels are set as such:

      |Difficulty|Amount of numbers shown|
      |---|---|
      |Easy|40|
      |Medium|34|
      |Hard|28|
      |Very Hard|24|

- The Sudoku Generator algorithm to create the filled Sudoku (Sudoku Solution);
- A Sudoku Masking Pattern according to the different difficulty level to create the Sudoku Puzzle from the Sudoku Solution;
- A Sudoku tester to validate the Sudoku Solution;
- A Sudoku Solver to verify if the Sudoku Puzzle is solvable; and
- An export of the Sudoku Puzzle and Sudoku Solution as individual .csv files.

     


 
