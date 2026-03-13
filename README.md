# FacebookFront

A static front-end clone of the Facebook desktop web interface, built with pure HTML and CSS. This project replicates the classic Facebook news feed layout including the header navigation bar, left sidebar, central timeline, and right sidebar with stories and friend requests.

## Overview

FacebookFront is a UI-only recreation of Facebook's desktop homepage. It demonstrates how to build a complex, multi-column social media layout using vanilla HTML and CSS without any JavaScript frameworks or build tools. The interface is presented in Spanish, reflecting the original author's locale.

## Features

- **Header Navigation Bar** -- Facebook logo, search bar, profile link, "Inicio" (Home) and "Crear" (Create) buttons, and notification icons (friends, messages, notifications) using Font Awesome and Material Icons.
- **Left Sidebar** -- Profile section, navigation links for Noticias (News Feed), Messenger, Watch, and Marketplace, plus sections for Pages, Groups, Events, Friend Lists, and Fundraisers.
- **Central Timeline** -- "Create Post" card with a user avatar and "What's on your mind?" prompt, styled to match Facebook's classic post composer.
- **Right Sidebar** -- Stories section with user avatars and timestamps, Friend Requests section with mutual friend counts, and a language selector footer.
- **Sticky Header** -- The top navigation bar remains fixed at the top of the viewport while scrolling.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 (Flexbox) | Layout, styling, and responsive design |
| [Font Awesome 4.7](https://fontawesome.com/v4/) | Icons (user, comment, bell, flag, group, etc.) |
| [Google Material Icons](https://fonts.google.com/icons) | Icons (search, message, visibility) |

No JavaScript, build tools, or package managers are used. The project is entirely static.

## Project Structure

```
FacebookFront/
├── index.html        # Main HTML file with the full page layout
├── css/
│   └── main.css      # All styles (header, sidebar, timeline, stories, etc.)
└── README.md         # This file
```

## Getting Started

### Prerequisites

- Any modern web browser (Chrome, Firefox, Safari, Edge)

### Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/FacebookFront.git
   cd FacebookFront
   ```

2. Open `index.html` in your browser:
   ```bash
   # macOS
   open index.html

   # Linux
   xdg-open index.html

   # Windows
   start index.html
   ```

   Alternatively, use a local development server such as the VS Code Live Server extension or Python's built-in HTTP server:
   ```bash
   python3 -m http.server 8000
   # Then visit http://localhost:8000
   ```

### Using a Live Server (recommended)

A live server provides automatic reloading when you edit files:

- **VS Code**: Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension, then right-click `index.html` and select "Open with Live Server".
- **Node.js**: Install and run `npx serve` in the project directory.

## Layout Details

The page uses a three-column Flexbox layout:

- **Left sidebar** (`flex: 0.9`) -- Navigation and quick links
- **Timeline** (`flex: 2.5`) -- Central content area for posts
- **Right sidebar** (`flex: 1.5`) -- Stories, friend requests, and language options

The header is a sticky `flex` container with the Facebook logo and search bar on the left, and profile/navigation/icons on the right, set against the classic `#4060B8` Facebook blue.

## Notes

- All images are loaded from external URLs. An active internet connection is required for images to display.
- The UI text is in Spanish (e.g., "Noticias", "Solicitudes de amistad", "Historias").
- This is a static mockup -- there is no backend, authentication, or interactive functionality.

## License

This project is provided for educational and demonstration purposes.
