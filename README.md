# Tic-Tac-Toe
A simple, interactive Tic-Tac-Toe game built with Python using Object-Oriented Programming (OOP). Features robust error handling, input validation, and a clean, modular design.
The code is divided into two main classes to perfectly implement the Object-Oriented Programming (OOP) paradigm:

1. The Board Class:
This class is strictly responsible for the state and representation of the game board.

__init__: Initializes an empty board using a list containing 9 blank spaces.

display: Formats and prints the 3x3 grid to the terminal using the current state of the cells.

update_cell: Checks if the desired position is empty. If it is, it assigns the player's symbol (X or O) to that cell and returns True. Otherwise, it returns False.

check_winner: Contains a list of all winning combinations (rows, columns, and diagonals). It iterates through them to check if any combination is filled with the same symbol.

is_full: Checks if there are no blank spaces left in the list, indicating a draw.

2. The Game Class:
This class acts as the controller. It manages the game flow, user input, and turn-switching.

__init__: Creates an instance of the Board class and sets the starting player to X.

switch_player: Toggles the current turn between X and O.

start: Contains the main while loop that keeps the game running. It handles user inputs using try...except blocks to prevent the program from crashing if the user enters a letter instead of a number. After a valid move, it calls the board's methods to check for a win or a draw, ending the loop if either condition is met.
