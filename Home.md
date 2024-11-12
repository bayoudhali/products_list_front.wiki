# Product List Frontend Application

## 1. Introduction
This frontend application is designed to display and interact with a product list using a clean, user-friendly interface. The application is built with React and TypeScript and is designed to work seamlessly with the backend API, which provides product data and supports CRUD operations. The frontend also includes a custom tooltip component that displays product descriptions dynamically. This documentation provides setup instructions, architecture details, and best practices for managing the codebase.



## 2. Libraries and Technologies Used

* React: Frontend framework.
* TypeScript: Type safety and development support.
* MobX: State management.
* Axios: HTTP client for making API requests.
* Material UI (MUI): UI component library with Sass.
* Commitizen: For standardized Git commits.
* Yarn: Package manager.
* Node.js (v20.10.0): Runtime environment.

## 3. Installation

### Prerequisites:

* Node.js v20.10.0(v20 or higher)
* Yarn or npm (recommended)

### Steps to Install and Run:

**1. Clone the repository:**

`git clone <repository-url>`

`cd <repository>`

**2. Install dependencies using Yarn:**

`yarn install`

**3. Start the development server:**

`yarn start`

**4. Build the project for production:**

`yarn build`


## 4. Project Structure

![image](https://github.com/user-attachments/assets/3102ba81-91ca-4012-9663-691692fcd8c6)

* **Component-based architecture:** The application is built using a modular approach where each UI component is self-contained.
* **MobX for state management:** State is centralized and managed through MobX stores, allowing for reactivity and cleaner code.
* **Separation of concerns:** Services handle business logic and API interactions, while components focus on rendering UI elements.

## 5. Design Pattern

![image](https://github.com/user-attachments/assets/c8f50869-c782-44b3-ad2b-7efab2f1ec81)

This architectural blueprint for a React project demonstrates a well-organized and efficient structure where reusable components, built with TypeScript interfaces and styled using Sass, form the foundation. These components are utilized by various pages, which then communicate with the MobX store. The store acts as the **single source of truth**, ensuring consistent and centralized state management across the application. Service functions, invoked by the store, handle the logic and processing needed before interacting with external APIs. This flow ensures a clear separation of concerns, promotes reusability, and maintains a robust and scalable architecture, enhancing both development and maintenance efficiency.

## 6. Usage

### List of products:
* Get all products with pagination support.

### State Management:
* MobX is used to manage the application state across components, providing reactive updates to the user interface.

## 7. Version Control
The project follows a standardized commit message format using Commitizen to ensure consistent and readable commit messages.

### To push the code:
1. Stage your changes:

`git add .`

2. Create a commit using Commitizen by running:

`yarn run commit`

This will guide you through a series of prompts to format your commit message properly.

3. Push the commit to the repository:

`git push origin <branch-name>`

