# Figma Banner – HTML/CSS Conversion Project

## Author

* Erin Ermine

## Table of Contents

* [Introduction](#introduction)
* [Features](#features)
* [Tech Stack](#tech-stack)
* [Prerequisites](#prerequisites)
* [Installation](#installation)
* [Usage](#usage)
* [Collaborators](#collaborators)
* [Screenshots](#screenshots)

## Introduction

The **Figma Banner** project is a front-end development exercise focused on converting a Figma-designed web banner into a fully functional HTML and CSS implementation. It emphasizes accuracy in translating visual design into code while maintaining layout, typography, spacing, and styling fidelity.

This project highlights the ability to interpret design specifications and recreate them using modern front-end techniques, including Flexbox layout, custom styling, and responsive structure.

## Features

* **Figma-to-Code Conversion**

  * Accurately translates a visual design into a working web layout
  * Maintains design consistency (spacing, colors, typography)

* **Navigation Bar**

  * Centered menu layout with evenly spaced links
  * Embedded social media icons aligned to the right

* **Hero Section (Banner)**

  * Prominent name/title display
  * Introductory text block
  * Call-to-action button with hover effect
  * Circular profile image styling

* **Brand/Experience Section**

  * "Worked With" label
  * Grid-style logo display with bordered containers

* **Responsive Flexbox Layout**

  * Flexbox used throughout for alignment and spacing
  * Wrapping behavior for smaller screen adaptability

* **Custom Styling & Visual Design**

  * Dark theme UI
  * Drop shadow effects on CTA button
  * Rounded containers and consistent spacing

## Tech Stack

* **HTML5** – Semantic structure and layout
* **CSS3** – Styling and layout

  * Flexbox for layout management
  * Custom spacing and alignment
  * Hover effects and visual feedback
* **Google Fonts**

  * *Raleway* (headings)
  * *IBM Plex Mono* (body and UI text)
  * *Carattere* (imported for potential stylistic use)

## Prerequisites

To run this project, you only need:

* A modern web browser (Chrome, Edge, Firefox, etc.)
* Optional: Live Server extension (for development workflow)

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Navigate into the project directory:

   ```bash
   cd your-repo-name
   ```

3. Ensure all required files are included:

   * `index.html`
   * `style.css`
   * `/img.svg` folder (icons and logos)

4. Open the project:

   * Double-click `index.html`, or
   * Run with Live Server

## Usage

* Launch the webpage in a browser
* Navigate using the top menu links
* Click social icons to visit external profiles
* Interact with the "Let’s get started" button

This layout can serve as the foundation for a full portfolio site by expanding sections and adding interactivity.

## Collaborators

* Solo project (Erin Ermine)
* Figma

### Design Comparison (Figma → Implementation)

A side-by-side comparison showing the original Figma design and the final HTML/CSS implementation:

<img width="1911" height="822" alt="Screenshot 2026-04-17 085453" src="https://github.com/user-attachments/assets/acea2ffe-8a59-4d7b-b3ca-9bde4d87b8a9" />


**What I matched from the design:**

* **Layout & Structure:** Recreated the two-column hero layout with centered navigation and a balanced content/image split
* **Typography:** Matched font families, sizes, weights, and hierarchy using Raleway and IBM Plex Mono
* **Spacing & Alignment:** Replicated padding, margins, and vertical rhythm to maintain visual balance
* **Color Scheme:** Implemented the dark theme with accurate background, text, and accent colors
* **Call-to-Action Styling:** Reproduced button size, color, border radius, and hover effect
* **Imagery Treatment:** Applied circular image styling and positioning consistent with the design
* **Component Consistency:** Maintained uniform styling across navigation, content blocks, and logo containers

### CSS Responsiveness Example

Below is an example from this project demonstrating CSS code for `flex-wrap` and `min-height` to improve responsiveness:

<img width="1242" height="469" alt="Screenshot 2026-04-17 084955" src="https://github.com/user-attachments/assets/e8988d39-2dc3-42c9-914b-2e1c4417ead4" />


## Responsiveness Approach

A key focus of this project was improving responsiveness using core CSS layout techniques rather than relying on frameworks.

* **Flexbox with `flex-wrap: wrap`**

  * Enables elements to reposition and stack naturally on smaller screen sizes
  * Prevents layout overflow and horizontal scrolling

* **Use of `min-height`**

  * Ensures sections maintain structure while allowing them to expand as content wraps
  * Helps preserve visual spacing across different screen sizes

* **Strategic `margin-top` spacing**

  * Creates separation between stacked elements
  * Prevents overlapping when the layout shifts from horizontal to vertical

These techniques work together to create a flexible layout that adapts without breaking the visual hierarchy of the original Figma design.

## Notes & Future Improvements

* Improve mobile responsiveness with media queries
* Add JavaScript for interactivity (menu toggle, animations)
* Enhance accessibility (ARIA labels, contrast adjustments)
* Optimize assets and performance
* Expand into a full multi-section portfolio site
# Banner-Figma
Converting an example banner design on Figma to HTML and CSS code
