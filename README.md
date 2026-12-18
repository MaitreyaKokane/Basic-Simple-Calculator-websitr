# Calculator

A simple calculator web app built with HTML, CSS, and vanilla JavaScript. It was my first website, built to practice the basics.

<img width="844" height="931" alt="image of the calculator website" src="https://github.com/user-attachments/assets/624fbed4-a18b-403e-abf4-a65a8a8e087a" />


## Features

- Basic arithmetic: addition, subtraction, multiplication, division and power/exponent
- Decimal number support
- Clear button to reset the display
- Shows `Error` for invalid expressions
- Dark theme with highlighted operator buttons and hover/click effects

## Built With

- **HTML5** for structure
- **CSS3** for styling (Flexbox and Grid layout)
- **JavaScript (ES6)** for the calculator logic

## Getting Started

No installation or build tools needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/MaitreyaKokane/Basic-Simple-Calculator-websitr.git
   ```
2. Open the project folder:
   ```bash
   cd Basic-Simple-Calculator-websitr
   ```
3. Open `index.html` in your browser.

## Project Structure

```
├── index.html   # Page structure and calculator buttons
├── style.css    # Layout and styling
└── main.js      # Calculator logic
```

## How It Works

Each button calls a function in `main.js`:

- `appendToDisplay(input)` adds the pressed digit or operator to the display
- `clearDisplay()` empties the display
- `calculate()` evaluates the expression on the display and shows the result

## License

This project is open source and available under the [MIT License](LICENSE).
