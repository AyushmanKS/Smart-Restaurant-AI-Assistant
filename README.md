# Smart Restaurant AI Assistant

An AI-powered chatbot designed to assist customers with menu inquiries for a restaurant. This application leverages advanced AI capabilities to understand user requests and provide real-time menu information for breakfast, lunch, and dinner categories using a custom tool.

## Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Running the Application](#running-the-application)
- [Usage](#usage)
- [License](#license)

## Features

*   **AI-Powered Menu Inquiry**: Understands natural language questions about daily menus.
*   **Custom Tool Integration**: Utilizes a `getMenuTool` to fetch menu details for specific categories (breakfast, lunch, dinner).
*   **Conversational Interface**: Provides a web-based chat interface for user interaction.
*   **Scalable Architecture**: Built with LangChain.js for robust AI agent orchestration and Express.js for the backend.

## Technologies Used

*   **Node.js**: JavaScript runtime environment.
*   **Express.js**: Web framework for Node.js.
*   **LangChain.js**: Framework for developing applications powered by large language models.
*   **Google Generative AI (Gemini 1.5 Flash)**: The underlying Large Language Model (LLM) for natural language understanding and tool-calling capabilities.
*   **Zod**: TypeScript-first schema declaration and validation library, used for defining tool input schemas.
*   **Dotenv**: Loads environment variables from a `.env` file.
*   **HTML/CSS/JavaScript**: For the interactive frontend interface.

## Prerequisites

Before you begin, ensure you have met the following requirements:

*   **Node.js**: Version 18 or higher installed. You can download it from [nodejs.org](https://nodejs.org/).
*   **npm**: Node Package Manager, which comes with Node.js.
*   **Google Generative AI API Key**: Obtain one from the [Google AI Studio](https://aistudio.google.com/app/apikey).


## Getting Started

Follow these steps to set up and run the project locally.

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-username/smart-restaurant-ai-assistant.git
    cd smart-restaurant-ai-assistant
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

### Configuration

1.  **Create a `.env` file**: In the root directory of your project, create a file named `.env`.

2.  **Add your Google Generative AI API Key**: Open the `.env` file and add your API key as follows:
    ```env
    GOOGLE_API_KEY=YOUR_GOOGLE_GEMINI_API_KEY
    ```
    Replace `YOUR_GOOGLE_GEMINI_API_KEY` with the actual key you obtained.

3.  **Update `package.json`**: Ensure your `package.json` file includes `"type": "module"` for proper ES module handling:
    ```json
    {
      "name": "smart-restaurant-ai-assistant",
      "version": "1.0.0",
      "description": "An AI-powered chatbot for restaurant menu inquiries.",
      "main": "server.js",
      "type": "module",  
      "scripts": {
        "start": "node server.js",
        "test": "echo \"Error: no test specified\" && exit 1"
      },
      "keywords": [
        "AI",
        "chatbot",
        "restaurant",
        "langchain",
        "gemini",
        "express"
      ],
      "author": "",
      "license": "ISC",
      "dependencies": {
        "@langchain/community": "^0.0.55",
        "@langchain/core": "^0.1.66",
        "@langchain/google-genai": "^0.0.12",
        "dotenv": "^16.4.5",
        "express": "^4.19.2",
        "langchain": "^0.1.37",
        "zod": "^3.23.8"
      }
    }
    ```

### Running the Application

1.  **Start the server**:
    ```bash
    npm start
    ```
    or
    ```bash
    node server.js
    ```
    You should see a message in your terminal indicating that the server is running on port `3000`:
    ```
    Server is running on port http://localhost:3000
    ```

## Usage

1.  **Open your browser**: Navigate to `http://localhost:3000`.
2.  **Interact with the chatbot**: Type your menu-related questions into the input field and click "Send".
    *   Example questions:
        *   "What's in lunch?"
        *   "Show me the breakfast menu."
        *   "What do you have for dinner?"

The AI assistant will use its `getMenuTool` to retrieve and display the relevant menu items.

## License

This project is licensed under the ISC License.
