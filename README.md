# Roman Numeral Converter

A browser-based Roman Numeral Converter built using **HTML5, CSS3, and JavaScript** that converts decimal numbers into Roman numerals.
The project demonstrates core frontend development concepts including DOM manipulation, event handling, input validation, and algorithmic number conversion.

## Features

* Convert decimal numbers to Roman numerals
* Input validation for invalid numbers
* Range validation for supported values (1 – 9999)
* Instant conversion using JavaScript logic
* Clean and responsive user interface
* Animated output display

## Technologies Used

* HTML5
* CSS3
* JavaScript

## Project Structure

Roman Numeral Converter

* index.html — Main structure of the application
* styles.css — UI design and layout styling
* script.js — JavaScript logic for number conversion

## How to Run the Project

1. Clone or download this repository
2. Navigate to the project folder
3. Open **index.html** in any modern web browser
4. Enter a number and click **Convert** to see the Roman numeral output

## Validation Rules

The application validates user input before conversion:

* Displays an error if the input field is empty
* Accepts numbers **greater than or equal to 1**
* Accepts numbers **less than or equal to 9999**

## Conversion Logic

The converter uses predefined Roman numeral values and symbols to iteratively convert decimal numbers into their Roman numeral equivalents using a greedy algorithm.

Example:

| Number | Roman Numeral |
| ------ | ------------- |
| 4      | IV            |
| 9      | IX            |
| 58     | LVIII         |
| 1994   | MCMXCIV       |

## Author

Shreyansh Marwadi
