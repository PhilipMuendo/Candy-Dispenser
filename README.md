# Candy Dispenser - Stack Visualization

A colorful, interactive Python application that demonstrates stack data structure operations through a visual candy dispenser interface.

## Overview

This project implements a stack data structure using Python's `tkinter` library to create an engaging visual representation. Users can perform standard stack operations (push, pop, peek, check size, check if empty) while watching colorful candies stack up in real-time.

## Features

- **Visual Stack Representation**: Interactive canvas showing candies stacked vertically
- **Stack Operations**:
  - **PUSH**: Add a random colored candy to the stack (max 10 candies)
  - **POP**: Remove the top candy from the stack
  - **PEEK**: View the top candy without removing it
  - **CHECK SIZE**: Display the current number of candies in the stack
  - **IS EMPTY?**: Check if the stack is empty
- **9 Colorful Candies**: Red, Pink, Purple, Indigo, Blue, Cyan, Green, Yellow, and Orange
- **Capacity Limit**: Maximum of 10 candies can be stored
- **Real-time Status Updates**: Status bar shows current operation results

## Requirements

- Python 3.x
- tkinter (usually included with Python)

## Installation

No additional installation required! Just ensure you have Python 3.x installed on your system.

## Usage

1. Run the application:
   ```bash
   python dispenser.py
   ```

2. Use the buttons to interact with the stack:
   - Click **PUSH** to add a random candy to the stack
   - Click **POP** to remove the top candy
   - Click **PEEK** to see what's on top
   - Click **CHECK SIZE** to see how many candies are in the stack
   - Click **IS EMPTY?** to check if the stack is empty

3. Watch the visual representation update in real-time as you perform operations!

## How It Works

The application uses a Python list to implement the stack data structure:
- **Push**: Adds a candy (color name and hex code) to the end of the list
- **Pop**: Removes and returns the last candy from the list
- **Peek**: Returns the last candy without removing it
- **Size**: Returns the length of the list
- **Is Empty**: Checks if the list length is zero

The visual representation is drawn on a canvas, showing:
- A dispenser structure with side walls and base
- Colored circular candies stacked vertically
- A visual indicator showing the stack's capacity

## Stack Data Structure

This project demonstrates the Last-In-First-Out (LIFO) principle:
- The last candy added is the first one removed
- Operations only occur at the top of the stack
- Maximum capacity prevents stack overflow

## License

This project is open source and available for educational purposes.

## Author

Created as part of a data structures assignment.

