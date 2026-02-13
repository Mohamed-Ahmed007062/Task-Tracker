# Task Tracker

A simple and interactive task tracker application built with vanilla JavaScript, HTML, and CSS.

## Project Overview

This task tracker allows users to manage their tasks efficiently with the following features:
- Add new tasks
- Mark tasks as complete (moves to end of list with strikethrough)
- Unmark tasks to return them to pending status
- Delete tasks
- Persistent storage using localStorage

## Project Link

https://roadmap.sh/projects/task-tracker-js

## Features

### Core Functionality
- **Add Tasks**: Enter a task description and click "Add" or press Enter to add a new task
- **Complete Tasks**: Click the checkbox to mark a task as complete - it will move to the end of the list with a strikethrough effect
- **Uncomplete Tasks**: Click the checkbox again to return a completed task to pending status
- **Delete Tasks**: Remove any task by clicking the "Delete" button

### Technical Implementation
- Tasks are stored in an array of objects with `id`, `description`, and `completed` properties
- The `renderTasks()` function clears the DOM and re-renders all tasks based on the current state
- Tasks are automatically sorted: pending tasks appear first, completed tasks at the end
- Data persists across browser sessions using localStorage

## Technologies Used

- **HTML5** - Semantic markup structure
- **CSS3** - Modern styling with gradients, animations, and responsive design
- **JavaScript (ES6+)** - DOM manipulation, event handling, and localStorage API

## Getting Started

1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start adding and managing your tasks!

## File Structure

```
├── index.html      # Main HTML structure
├── styles.css      # Styling and animations
├── script.js       # JavaScript functionality
└── README.md       # Project documentation
```

## Learning Objectives

This project helps practice:
- Array manipulation in JavaScript
- Event handling (click, keyboard events)
- Dynamic DOM updates
- LocalStorage for data persistence
- CSS animations and responsive design

## License

This project is open source and available for educational purposes.
