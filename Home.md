## Welcome to my C-ProgrammingCourse wiki!

This repository contains all the code from my labs throughout the course.

Here is a short break-down on what each program does:

## Lab 0:
This is just a simple printf statement of "This is my Lab 0 program!"

## Lab 1:
This program calculates the mean and standard deviation from 3 user-entered integers.

## Lab 2:
This is a resistor calculator. The user inputs the 4 colour bands of their resistor and the program will return the resistance and tolerance of the resistor.

## Lab 3:
### Part 1:

This is a change calculator. The user inputs an amount in cents less than 100 and the program returns the change using the least amount of coins.

### Part 2:

This is a basic calculator where the user inputs 2 numbers and an elementary operation with the program printing the result.

## Lab 4:
### Part 1:

This program prints a triangle of "^" with a user-chosen number of rows between 1 and 20 inclusively.

### Part 2:

This program converts a binary number to decimal or vice-versa.

## Lab 5:
This program prints out Pascal's Triangle to a user-chosen number of rows between 1 and 13 inclusively.

## Lab 6:
This is the first lab of the Othello game lab series. This program initializes a game board based off of user-chosen size (4x4-26x26). It then allows the user to set up a "scenario" by allowing them to drop tiles anywhere on the board. After "!!!" is imputed, the program will print the available moves for each colour and the user can make one legal move.

## Lab 7:
### Part 1:

This program is built onto lab 6 by being a functional Othello game. The "scenario" setup is removed and the user plays an "AI" opponent. I implemented the algorithm our instructor's told us to. This program bases its move on whichever would flip the most amount of tiles.

### Part 2:

In this program, I now use my own "AI" opponent. There are 3 main decisions the opponent makes. The first is an override which will make any move that results in its opponent not having any moves available. If no such move exists, it will make the move with the highest score. The move score is the sum of:

A) the number opponent tiles which would be flipped.

B) the position of the tile being placed. To get the score for this part, the program compares the position to that of another array storing the scores for each spot on the board. The scores for the spots follow a similar model to the scores found in the board here: http://othellomaster.com/OM/Report/HTML/report.html

## Lab 8:

This program is meant to maintain a personal music library using linked lists. We were given skeleton code but had to create most of the "magic". This involved creating a node structure to store artist, song and genre. We then created functions to insert, delete, search by song name, print, and quit. Insertion and deletion involved using `malloc` to dynamically allocate memory and then freeing it when deleting.

## Lab 9:

This program is a continuation of the personal music library program from lab 8. This time, we needed to implement a Cocktail sorting algorithm which sorts the library alphabetically by artist and then, in the case of a tie, by song name.
