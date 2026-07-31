# 🎰 Text-Based Slot Machine

A simple **text-based slot machine game built with Python**. This project runs entirely in the terminal and allows players to deposit money, choose the number of betting lines, place bets, spin the slot machine, and win based on matching symbols.

## ✨ Features

* 💰 Deposit money into your balance
* 🎯 Choose the number of betting lines
* 💵 Place a bet on each line
* 🎰 Randomly generate a 3×3 slot machine
* 🔤 Multiple symbols with different probabilities
* 🏆 Calculate winnings based on matching symbols
* 📊 Display winning lines
* 💳 Track the player's balance
* 🔄 Continue playing or quit at any time
* ✅ Validate user input and betting limits

## 🛠️ Technologies Used

* **Python 3**
* `random` module

## 🎮 How to Play

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project directory

```bash
cd text_based_slot_machine
```

### 3. Run the game

```bash
python main.py
```

## 🕹️ Gameplay

When you start the game, you will first be asked to enter your deposit:

```text
What would you like to deposit? $100
```

Next, choose the number of lines you want to bet on:

```text
Enter the number of lines to bet on (1-3)? 2
```

Then enter your bet per line:

```text
What would you like to bet on each line? $20
```

The slot machine will then generate a random 3×3 grid:

```text
A | B | C
D | D | D
A | C | B
```

The game checks your selected lines for matching symbols and calculates your winnings.

## 🎰 Slot Machine Symbols

The game uses four different symbols:

| Symbol | Frequency | Value |
| ------ | --------- | ----- |
| A      | 2         | 5×    |
| B      | 4         | 4×    |
| C      | 6         | 3×    |
| D      | 8         | 2×    |

Symbols with a higher frequency are more likely to appear, while symbols with lower frequency have a higher payout value.

## 📌 Game Rules

* Minimum bet per line: **$1**
* Maximum bet per line: **$100**
* Maximum number of betting lines: **3**
* The total bet is calculated as:

```text
Total Bet = Bet Per Line × Number of Lines
```

* A player must have enough balance to cover the total bet.
* A winning line requires all three symbols in that line to match.
* Winnings depend on the value of the matching symbol.

## 🧠 Concepts Practiced

This project was created to practice fundamental Python programming concepts, including:

* Functions
* `while` loops
* `for` loops
* Conditional statements
* Lists
* Dictionaries
* Random number generation
* User input validation
* Function arguments and return values
* Nested loops
* Matrix/list manipulation
* Basic game logic

## 🚀 Future Improvements

Possible improvements for future versions include:

* Add multiple rounds automatically
* Add colored terminal output
* Add diagonal winning lines
* Add more symbols
* Add sound effects
* Add a graphical user interface (GUI)
* Add a leaderboard or high-score system
* Improve the betting and payout system

## 📄 License

This project is created for educational and learning purposes.
