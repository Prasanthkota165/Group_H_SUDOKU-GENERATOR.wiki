# User Manual #
This User Manual explains how to run the Sudoku Generator program.

Before starting, it is recommended that your PC/Laptop has a C compiler installed and the necessary software to run the code. If you do not, then a compiler can be downloaded by following the instruction on this [link](https://github.com/Prasanthkota165/Group_H_SUDOKU-GENERATOR/blob/development/lib/04_CompileCwithGCC.pdf). 

The program can be acquire via two ways:
### GitHub Cloning ###
If you have git already installed on your PC/Laptop, then you can clone the repository of the master branch. 

### Download Zip ###
If you do not have git installed, then you can simply download the [zip file](https://github.com/Prasanthkota165/Group_H_SUDOKU-GENERATOR.git) containing the entire repository of the program.   
  
## Installation Instructions ##

1. Open your PC/Laptop terminal (Cygwin if using Windows) and set your directory at "/Group_H_SUDOKU-GENERATOR".   

2. On the terminal, type in either: 
    * `make sudoku`
    * `make runallsudoku` 

3. `make sudoku` will simply compile the program while `make runallsudoku` will compile and run the program.

## Run the program ##
1. On the terminal (Cygwin if using Windows), set your directory at "/Group_H_SUDOKU-GENERATOR".   

2. On the terminal, type in either: 
    * `make runsudoku`
    * `make runallsudoku`

3. An input message will appear requesting the Sudoku Puzzle's difficulty level. Input the **number** relevant to the difficulty level shown on the terminal and press ENTER. Their are 4 difficulty levels:
	- **0** - Easy:        40 numbers are shown on the puzzle
	- **1** - Medium:      34 numbers are shown on the puzzle
	- **2** - Hard:	       28 numbers are shown on the puzzle 
	- **3** - Very Hard:   24 numbers are shown on the puzzle

4. The next input message will appear requesting the number of Sudoku Puzzle's to be generated. You can request a maximum of 40 Sudoku's per software run. Input the requested number of Sudoku puzzle on the terminal and press ENTER. 

5. A message will appear on the terminal showing your inputs. This indicates that the program has created the Sudoku's and the program can end by pressing ENTER.  

6. The output of the program will generate pairs of .CSV files in the "/Group_H_SUDOKU-GENERATOR/output" directory equal to the number of requested puzzles in the program. The naming format of the Sudoku files are as such:
    * sudoku_puzzle_"difficulty level"_"iteration".csv
    * sudoku_answer_"difficulty level"_"iteration".csv

### Example ###
Let say you want to generate three (3) hard Sudoku puzzles:
1. Set your terminal directory to: .../Group_H_SUDOKU-GENERATOR;
2. Type on the terminal: `make runallsudoku`
3. Press the "ENTER" key;
4. When requesting difficulty level, type in: **2**; 
5. Press the "ENTER" key;
6. When requesting Number of Sudokus, type in: **3**;
7. Press the "ENTER" key;
8. The terminal will show:
>     Difficulty level: 2
>     Number of sudokus: 3
>     Sudoku generator has finished creating 3 sudoku(s).
>     Press enter to exit
9. Press the "ENTER" key;
10. The Sudoku .CSV files are located in the ".../Group_H_SUDOKU-GENERATOR/output" directory and will create files with names as such:
>     sudoku_answer_hard_1.csv
>     sudoku_answer_hard_2.csv
>     sudoku_answer_hard_3.csv
>     sudoku_puzzle_hard_1.csv
>     sudoku_puzzle_hard_2.csv
>     sudoku_puzzle_hard_3.csv
      
### Notes ###
1. If you run the program again and generating Sudoku's with the same difficulty level as previously generated, then the program will write the new data over the Sudoku files that are currently in the /output directory.   




 