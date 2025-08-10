# EscapeMan Shopify Store

A full-stack, production-ready e-commerce storefront built with Next.js, TypeScript, Shopify, and a custom Node.js backend. This project provides a complete solution for a modern online store, featuring user authentication, shopping cart management, and a seamless checkout process powered by Shopify.

![Shopify Shop Frontpage](./media/frontpage.png)

## ✨ Features

- **Shopify Integration**: Leverages the Shopify Storefront API for products, collections, and checkout.
- **Full-Stack Architecture**: Combines a Next.js frontend with a powerful Node.js/GraphQL backend.
- **User Authentication**: Complete user lifecycle including signup, login, logout, and password recovery.
- **Shopping Cart**: Persistent cart functionality with add, update, and remove item capabilities.
- **Account Management**: Users can view their order history and manage shipping addresses.
- **Static Site Generation (SSG)**: Blazing-fast performance with statically generated product and category pages.
- **Custom API**: A GraphQL API built with Nexus and Apollo Server for custom business logic.
- **Styled Components**: A modern and maintainable CSS-in-JS styling solution.

## 🛠️ Tech Stack

- **Frontend**: Next.js, React, TypeScript, Apollo Client
- **Backend**: Node.js, Apollo Server, Nexus, Prisma
- **E-commerce Platform**: Shopify (Storefront API)
- **Styling**: Styled Components
- **Database ORM**: Prisma (compatible with PostgreSQL, MySQL, MongoDB)

## 🏗️ Architecture

The application follows a decoupled architecture where the Next.js frontend communicates with both the Shopify Storefront API and a custom GraphQL backend.

```mermaid
graph TD
    A[Client Browser] --> B{Next.js Frontend};
    B --> C[Shopify Storefront API];
    B --> D[Custom GraphQL API];
    D --> E[Prisma ORM];
    E --> F[Database];

    subgraph "Third-Party"
        C
    end

    subgraph "Our Application"
        B
        D
        E
        F
    end
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v14 or later)
- [npm](https://www.npmjs.com/) or [Yarn](https://yarnpkg.com/)
- A Shopify store with API access enabled

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/Nabeel70/EscapeMan-Shopify-Store.git your-project-name
    cd your-project-name
    ```

2.  **Install dependencies:**
    ```sh
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env.local` file in the root of your project and add the following variables:

    ```env
    # A complex secret for encrypting cookies
    COOKIE_CRYPT="your-complex-secret-key"

    # Your Shopify store's GraphQL endpoint
    SHOPIFY_GRAPHQL_ENDPOINT="https://your-shop-name.myshopify.com/api/2023-01/graphql.json"

    # Your Shopify Storefront Access Token (retrieved from your Shopify admin)
    STOREFRONT_ACCESS_TOKEN="your-storefront-access-token"

    # The endpoint for your local GraphQL API
    LOCAL_API_GRAPHQL_ENDPOINT="http://localhost:3000/api/graphql"
    ```

### Running the Development Server

1.  **Start the application:**
    ```sh
    npm run dev
    ```

2.  **Open your browser:**
    Navigate to `http://localhost:3000` to see your store in action.

## ⚙️ API

The custom backend exposes a single GraphQL endpoint:

-   **Endpoint**: `/api/graphql`
-   **Description**: Handles custom operations such as user management, order history, and address updates that are not covered by the Shopify Storefront API.

## 📸 Screenshots

*(Add more screenshots of your application here)*

| Front Page                               |
| ---------------------------------------- |
| ![Front Page](./media/frontpage.png) |

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

