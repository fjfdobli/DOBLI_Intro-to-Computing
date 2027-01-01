# Intro to Computing

A single web page that collects four beginner JavaScript assignments: unit converters, an income tax calculator, a factorial and sum tool, and a simple payroll.

## What it does

- Assignment 1, temperature: converts Celsius to Fahrenheit or Fahrenheit to Celsius, picked from a dropdown, and shows the result to four decimal places.
- Assignment 1, length: converts meters to feet as you type.
- Assignment 2, income tax: lists the tax brackets in pesos and computes the tax due for a taxable income you enter, with a reset button.
- Assignment 3, N factorial: computes the factorial of a number, and the sum of the numbers from 1 to N.
- Assignment 4, simple payroll: takes an employee's name, daily rate and days worked, and shows the basic salary in pesos.

## Built with

- HTML, CSS and plain JavaScript, all inline in `index.html`
- [W3.CSS](https://www.w3schools.com/w3css/) for the page layout
- Google Fonts (Oswald, Open Sans) and Font Awesome 4.7, loaded from CDNs

## How to run it

No build step or install is needed.

1. Clone the repository.
2. Open `index.html` in a web browser.

The stylesheet, fonts and icons load from the internet, so the page looks plain when offline. The calculators still work.

## Project structure

- `index.html`: the page itself, with all four assignments and their scripts inline.
- `script.js`: draft notes for assignments 1, 3 and 4. It mixes JavaScript with Java and HTML snippets, is not linked from `index.html` and does not run on its own.
- `style.css`: an unused stylesheet for an income tax page. It is not linked from `index.html`.
- `LICENSE`: the license file.
- `.gitattributes`: line ending settings.

## Known gaps

- The Average Sum button in assignment 3 has no function behind it, so it does nothing.
- The length converter only goes from meters to feet, although its heading mentions both directions.
- The income tax calculator shows nothing for an income of exactly 250,000.
- The temperature converter shows its result, then stops with a console error because the icon and message elements it looks for are not on the page.

## School project

Written for an introductory computing course in 2022.
