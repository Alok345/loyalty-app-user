# 🌟 Loyalty Sphere: Elevating Customer Engagement 🌟

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Shadcn/UI](https://img.shields.io/badge/Shadcn/UI-000000?style=for-the-badge&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![next-intl](https://img.shields.io/badge/next--intl-297ACC?style=for-the-badge&logo=next.js&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)

## Project Overview

Welcome to **Loyalty Sphere**, a cutting-edge web application crafted to redefine the customer loyalty experience. Developed by **Alok345**, this project delivers a modern, intuitive, and seamless platform for earning and redeeming loyalty points. Built with the latest Next.js 16 framework, Loyalty Sphere combines real-time capabilities like QR code scanning with a dynamic, internationalized user interface to create a truly engaging experience for users.

Our mission is to empower businesses to foster stronger customer relationships through a transparent and rewarding loyalty program. From scanning QR codes for points to browsing a rich rewards catalog and managing transactions, every interaction is designed for efficiency and delight.

## ✨ Key Features

Loyalty Sphere is packed with functionalities designed to provide a comprehensive and user-friendly experience:

*   **📱 Instant QR Code Scanning**:
    Leveraging `html5-qrcode`, users can effortlessly scan QR codes directly from their device camera to instantly earn loyalty points, making point accumulation quick and interactive.

*   **📜 Detailed Transaction History**:
    A transparent and easily accessible record of all point transactions, including both earned and redeemed points, empowering users with full visibility into their loyalty journey.

*   **🎁 Dynamic Rewards Catalog**:
    Explore a beautifully designed and responsive grid layout of available rewards. Users can browse, discover, and select items that pique their interest.

*   **🛒 Seamless Shopping Cart System**:
    *   **Effortless Item Management**: Add desired rewards to the cart with a single tap.
    *   **Quantity Control**: Easily adjust item quantities using intuitive `+` / `-` controls.
    *   **Quick Cart Access**: A persistent "Go to Cart" summary bar provides real-time updates and quick navigation to the cart.

*   **🛍️ Streamlined Checkout Flow**:
    A simple and intuitive multi-step form ensures a smooth finalization of reward redemptions, capturing essential collection details like Name, Mobile, and Shop.

*   **🌍 Robust Internationalization (i18n)**:
    *   **Multi-Language Support**: Full support for diverse languages (e.g., English, Hindi), catering to a global user base.
    *   **Clean URL Structure**: Implemented without visible locale prefixes in the URL, providing a cleaner user experience.
    *   **Locale Persistence**: Ensures a consistent experience by remembering user language preferences via cookies.

*   **🔐 Secure Authentication**:
    Dedicated Login and Signup pages are set up with a mock implementation, ready for robust backend integration to secure user data and access.

*   **🎨 Premium UI/UX**:
    *   **Shadcn/UI Components**: Crafted with elegant and accessible components from Shadcn/UI (built on Radix Primitives).
    *   **Mobile-First Responsiveness**: Designed from the ground up to provide an exceptional experience across all device sizes.
    *   **Dark Mode Support**: Aesthetically pleasing dark mode option for enhanced user comfort and preference.

## 🚀 Tech Stack

Loyalty Sphere is engineered with a powerful and modern technology stack, ensuring high performance, scalability, and maintainability.

### Core Technologies

*   **Framework**: [Next.js 16](https://nextjs.org/) (App Router & Turbopack)
*   **Language**: [TypeScript](https://www.typescriptlang.org/)
*   **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
*   **UI Components**: [Shadcn/UI](https://ui.shadcn.com/) (Built on [Radix UI](https://www.radix-ui.com/))
*   **Internationalization**: [next-intl](https://next-intl-docs.vercel.app/)
*   **Backend as a Service (BaaS)**: [Firebase](https://firebase.google.com/)
*   **Animations**: [Framer Motion](https://www.framer.com/motion/)

### Libraries & Tools

*   **QR Scanning**: [`html5-qrcode`](https://github.com/mebjas/html5-qrcode)
*   **Icons**: [Lucide React](https://lucide.dev/)
*   **PWA Support**: [`@ducanh2912/next-pwa`](https://next-pwa.js.org/)
*   **Date Utilities**: `date-fns`
*   **Class Utilities**: `clsx`, `class-variance-authority`, `tailwind-merge`
*   **Animations**: `tw-animate-css`
*   **Linting**: `ESLint`
*   **Type Checking**: `TypeScript`

## 📂 Project Structure

A clean and modular architecture facilitates easy navigation and understanding of the codebase:

```
loyalty-app-user/
├── .gitignore               # Specifies intentionally untracked files to ignore
├── README.md                # This comprehensive README file
├── components.json          # Shadcn UI components configuration
├── eslint.config.mjs        # ESLint configuration for code quality
├── messages/                # Internationalization (i18n) translation files
│   ├── en.json              # English language translations
│   └── hi.json              # Hindi language translations
├── next.config.ts           # Next.js configuration file
├── package-lock.json        # Locks dependency versions
├── package.json             # Project dependencies and scripts
├── postcss.config.mjs       # PostCSS configuration for Tailwind CSS
├── public/                  # Static assets (images, fonts, etc.)
├── src/                     # Main application source code
│   ├── app/                 # Next.js App Router pages and layouts
│   │   ├── (auth)/          # Authentication routes (Login, Signup)
│   │   │   ├── login/
│   │   │   └── signup/
│   │   └── (dashboard)/     # Main application routes
│   │       ├── history/     # Transaction history page
│   │       ├── rewards/     # Rewards catalog page
│   │       └── scan/        # QR code scanning page
│   ├── components/          # Reusable UI components and feature-specific components
│   │   ├── ui/              # Shadcn/UI auto-generated components
│   │   ├── CartProvider.tsx # Context provider for shopping cart state
│   │   └── Sidebar.tsx      # Application sidebar component
│   ├── lib/                 # Utility functions, helpers, and mock data
│   │   └── utils.ts         # General utility functions
│   └── types/               # TypeScript type definitions
├── tsconfig.json            # TypeScript configuration file
└── ...
```

## 🛠️ Getting Started

Follow these steps to set up and run the Loyalty Sphere application on your local machine.

### Prerequisites

*   **Node.js**: Version 18.x or higher (LTS recommended)
*   **npm** or **Yarn**: Package manager

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Alok345/loyalty-app-user.git
    cd loyalty-app-user
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    # OR
    yarn install
    ```

3.  **Environment Variables**:
    Create a `.env.local` file in the root directory and add any necessary environment variables. For a full-fledged application, you would typically include Firebase credentials, API keys, etc.
    ```
    # Example:
    # NEXT_PUBLIC_FIREBASE_API_KEY=YOUR_FIREBASE_API_KEY
    # NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=YOUR_FIREBASE_AUTH_DOMAIN
    # NEXT_PUBLIC_FIREBASE_PROJECT_ID=YOUR_FIREBASE_PROJECT_ID
    # ... and other Firebase config variables
    ```
    *(Note: For this initial setup, mock authentication is in place, so these might not be strictly necessary, but it's good practice for future integration.)*

### Running the Application

1.  **Start the development server**:
    ```bash
    npm run dev
    # OR
    yarn dev
    ```

2.  **Open in browser**:
    The application will be accessible at [http://localhost:3000](http://localhost:3000).

3.  **Build for Production**:
    To create an optimized production build:
    ```bash
    npm run build
    # OR
    yarn build
    ```
    Then, to start the production server:
    ```bash
    npm run start
    # OR
    yarn start
    ```

## 💡 Usage

Once the application is running, you can:

*   **Navigate** to the various sections using the sidebar (e.g., Scan, History, Rewards).
*   **Explore** the rewards catalog and add items to your cart.
*   **Simulate** point earning by interacting with the QR Code Scanner (a camera-enabled device is required for actual scanning).
*   **Switch languages** to experience the internationalization features.
*   **Toggle Dark Mode** to see the UI adapt.

## 🤝 Contributing

Contributions are always welcome! If you have suggestions for improvements, new features, or bug fixes, please feel free to:

1.  Fork the repository.
2.  Create a new branch (`git checkout -b feature/your-feature-name`).
3.  Make your changes.
4.  Commit your changes (`git commit -m 'Add new feature'`).
5.  Push to the branch (`git push origin feature/your-feature-name`).
6.  Open a Pull Request.

Please ensure your code adheres to the project's coding standards and includes appropriate tests.

## 📄 License

This project is licensed under the **MIT License**. See the `LICENSE` file for more details.

---

Crafted with passion by **Alok345** ✨