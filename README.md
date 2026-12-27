# Color Flipper 🎨

A simple Color Flipper project built using **HTML, CSS, and JavaScript**. It allows users to change the webpage background color by clicking buttons or generate a random RGB color.

## Features

- **Green Button:** Changes the background color to green.
- **Red Button:** Changes the background color to red.
- **Blue Button:** Changes the background color to blue.
- **Random Button:** Generates a random RGB color and applies it to the background.

## Technologies Used

- HTML5
- CSS3
- JavaScript

## How It Works

1. The user clicks one of the color buttons.
2. The `setColor()` function changes the background color to the selected color.
3. The `randomColor()` function generates three random values for Red, Green, and Blue.
4. These values are combined into an RGB color using a template literal.
5. The background color of the webpage is updated dynamically using JavaScript DOM manipulation.

## Project Structure

```text
Color-Flipper/
│
├── index.html
├── index.js
└── README.md
```

## How to Run

1. Clone this repository:
   ```bash
   git clone YOUR_REPOSITORY_URL
   ```
2. Open the project folder.
3. Open `index.html` in your browser.
4. Click the buttons to change the background color.

## What I Learned

Through this project, I practiced:

- JavaScript functions
- DOM manipulation
- Event handling using `onclick`
- Changing CSS styles using JavaScript
- `Math.random()` and `Math.floor()`
- Template literals
- Generating random RGB colors

## Future Improvements

- Display the current color's RGB or HEX code.
- Add more predefined colors.
- Add a copy-color-code feature.

---

**Project:** Color Flipper  
**Status:** Completed  
**Purpose:** Beginner JavaScript DOM manipulation practice.