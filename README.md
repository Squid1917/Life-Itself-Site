# Life-Itself-Site

This repository hosts the official website for the Life-Itself simulation project. It provides a public-facing platform to showcase the simulation, host the interactive client, and share documentation about the project's development.

## Features
* **Interactive WebGL Build:** A playable, browser-based version of the `Life-Itself-Client` Unity project, allowing users to visualize the simulation without any installation.
* **Project Overview:** A detailed breakdown of the entire project, including its purpose, core concepts, and the technologies used.
* **Technical Breakdown:** Documentation explaining the architecture of the distributed system, from the headless C# simulation on the server to the front-end clients.
* **Links to Repositories:** Direct links to the other repositories in the project suite (`Life-Itself` and `Life-Itself-Client`).

## Architecture
The project is built on a distributed architecture with three distinct components, each managed in its own repository:

1.  **Life-Itself:** The core C# console application that runs the headless life simulation on a remote server. It manages the NPCs, the world state, and broadcasts real-time data via a WebSocket server.
2.  **Life-Itself-Client:** A Unity project that connects to the simulation server via WebSockets to provide a graphical, real-time visualization of the world.
3.  **Life-Itself-Site (This Repository):** The website that hosts the WebGL build of the client and provides comprehensive project information.

## Getting Started
To get the site running locally, simply clone the repository and open the `index.html` file in your browser.
