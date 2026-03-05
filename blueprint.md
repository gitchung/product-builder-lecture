
# Lotto Number Generator

## Overview

This is a simple and visually appealing web application that generates random lottery numbers. It's built with modern web standards, including HTML, CSS, and JavaScript, and uses Web Components to create reusable UI elements.

## Design and Features

*   **Responsive Design:** The layout adapts to different screen sizes, ensuring a good experience on both mobile and desktop.
*   **Modern Aesthetics:** The design features a clean layout, a vibrant color scheme, subtle textures, and smooth animations.
*   **Web Component:** The lottery numbers are displayed using a custom `<lotto-ball>` element, which encapsulates its own structure, style, and behavior.
*   **Interactive Experience:** A "Generate Numbers" button initiates the lottery draw with an engaging animation sequence.

## Current Plan

*   **Objective:** Transform the initial "Hello, world!" page into a fully functional and styled lottery number generator.
*   **Steps:**
    1.  **Modify `index.html`:** Update the HTML structure to include a title, a button to generate numbers, and a container to display the results.
    2.  **Modify `style.css`:** Apply a modern and responsive design to all visual elements, including the layout, typography, colors, and animations.
    3.  **Modify `main.js`:**
        *   Implement the logic to generate 6 unique random numbers between 1 and 45.
        *   Create a `LottoBall` custom element to display each number with its own style and animation.
        *   Add an event listener to the button to trigger the number generation and display.
