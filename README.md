# Semantic HTML Layout (No-Div Challenge)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

A front-end layout challenge focused on building a classic multi-column web structure **without using a single `<div>` tag**. This project relies entirely on semantic HTML5 tags and CSS Flexbox to achieve a clean and modern layout.

---

## The Challenge

Modern web development often suffers from "divitis"—the over-use of generic `<div>` containers. The goal of this project was to replicate a standard website wireframe using **only semantic structural elements**

## Architecture & Semantic Mapping

Instead of using `div` wrappers, the layout utilizes the native block-level characteristics of HTML5 semantic elements mapped to a Flexbox grid:

* **`<body>`**: Acts as the primary vertical Flexbox container, stacking the layout rows.
* **`<header>`**: Top-level branding area.
* **`<nav>`**: Global navigation menu.
* **`<section>`**: Serves as the horizontal Flexbox container wrapper for the main content area.
* **`<aside>`**: Used for both the left and right secondary content sidebars.
* **`<main>`**: Dedicated to the dominant, high-priority central content.
* **`<footer>`**: Bottom-level information and baseline row.

![Alternative Text](./preview.png)