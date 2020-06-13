## Welcome ##
This User Manual explains how to run the Sudoku Generator program.

Before starting, it is recommended that your PC/Laptop has a C compiler installed and the necessary software to run the code. If you do not, then a compiler can be downloaded by following the instruction on this [link](https://github.com/Prasanthkota165/Group_H_SUDOKU-GENERATOR/blob/development/lib/04_CompileCwithGCC.pdf). 

The program can be acquire via two ways:
### GitHub Cloning ###
If you have git already installed on your PC/Laptop, then you can clone the repository of the master branch. 

### Download Zip ###
If you do not have git installed, then you can simply download the [zip file](https://github.com/Prasanthkota165/Group_H_SUDOKU-GENERATOR.git) containing the entire repository of the program.   
  
## Installation Instructions ##

1. Open your PC/Laptop terminal (Cygwin if using Windows) and set your directory at "/Group_H_SUDOKU-GENERATOR".   

2. On the terminal, type in: make sudoku

## Run the program ##
1. On the terminal (Cygwin if using Windows) and set your directory at "/Group_H_SUDOKU-GENERATOR".   
2. On the terminal, type in: bin/SUDOKU.exe
3. An input message will appear requesting the Sudoku Puzzle's difficulty level. Input the number relevant to the difficulty level shown on the terminal and press ENTER. Their are 4 difficulty levels:
	- 0 - Easy: 	   40 numbers are shown on the puzzle
	- 1 - Medium:	   34 numbers are shown on the puzzle
	- 2 - Hard:	   28 numbers are shown on the puzzle 
	- 3 - Very Hard:   24 numbers are shown on the puzzle

4. The next input message will appear requesting the number of Sudoku Puzzle's to be generated.You can request a maximum of 40 Sudokus per software run. Input the requested number of Sudoku puzzle on the terminal and press ENTER. 

5. The output of the program will generate pairs of .CSV files in the "/Group_H_SUDOKU-GENERATOR/output" directory  equal to the number of requested puzzles in the :
	- Sudoku puzzle;
	- Sudoku solution; 

For example, if the input request is ten hard Sudoku puzzles, the the program will generate 
ten Sudoku puzzles and their ten respective Sudoku solutions. 
 