# RPM Calculator Project Wiki

## Overview

The RPM Calculator is a simple web application designed to calculate the Revolutions Per Minute (RPM) of a vehicle's engine based on user input. It takes into account the vehicle's speed, tire diameter, rear gear ratio, and transmission gear ratio to compute the RPM.

## Project Structure

The project consists of three main files:

- [`calc_app.js`](command:_github.copilot.openRelativePath?%5B%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fworkspaces%2FRPM-Calculator%2Fcalc_app.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%5D "/workspaces/RPM-Calculator/calc_app.js"): Contains the logic for calculating the RPM and interacting with the HTML document to display the result.
- [`calc_style.css`](command:_github.copilot.openRelativePath?%5B%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fworkspaces%2FRPM-Calculator%2Fcalc_style.css%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%5D "/workspaces/RPM-Calculator/calc_style.css"): Defines the styling for the web application, ensuring responsiveness and a user-friendly interface across different devices.
- [`calc.html`](command:_github.copilot.openRelativePath?%5B%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fworkspaces%2FRPM-Calculator%2Fcalc.html%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%5D "/workspaces/RPM-Calculator/calc.html"): The HTML document that provides the structure of the web application, including input fields for the user to enter the necessary data.

## Key Components

### HTML Structure

The main HTML structure is defined in [`calc.html`](command:_github.copilot.openRelativePath?%5B%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fworkspaces%2FRPM-Calculator%2Fcalc.html%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%5D "/workspaces/RPM-Calculator/calc.html"), which includes:

- A title and description for the calculator.
- Input fields for speed (MPH), tire diameter (inches), rear gear ratio, and transmission gear ratio.
- A disabled input field to display the calculated RPM.
- A "Calculate" button that triggers the RPM calculation when clicked.

### JavaScript Functionality

The JavaScript file [`calc_app.js`](command:_github.copilot.openRelativePath?%5B%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fworkspaces%2FRPM-Calculator%2Fcalc_app.js%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%5D "/workspaces/RPM-Calculator/calc_app.js") contains the `CalcRPM` function, which performs the following steps:

1. Retrieves the input values from the HTML document.
2. Validates the input values to ensure they are positive numbers.
3. Calculates the final gear ratio and the RPM based on the input values.
4. Displays the calculated RPM in the HTML document.

### CSS Styling

The styling for the application is defined in [`calc_style.css`](command:_github.copilot.openRelativePath?%5B%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fworkspaces%2FRPM-Calculator%2Fcalc_style.css%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%5D "/workspaces/RPM-Calculator/calc_style.css"), which includes:

- Styling for the input fields, labels, and the "Calculate" button.
- Responsive design rules to ensure the application is usable on devices of various sizes, from mobile phones to desktops.
- Custom styling for the title, description, and the main container to enhance the visual appeal of the application.

## Usage

To use the RPM Calculator:

1. Open the [`calc.html`](command:_github.copilot.openRelativePath?%5B%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fworkspaces%2FRPM-Calculator%2Fcalc.html%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%5D "/workspaces/RPM-Calculator/calc.html") file in a web browser.
2. Enter the vehicle's speed, tire diameter, rear gear ratio, and transmission gear ratio into the respective input fields.
3. Click the "Calculate" button to display the calculated RPM.

## Development

This project is structured to be simple and straightforward, making it easy for developers to understand and contribute to. Future enhancements can include adding more complex calculations, improving the UI/UX design, or incorporating additional vehicle parameters for more accurate calculations.