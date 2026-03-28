


-----

# 🌍 Yamu Travels - AI Trip Planner WebApp

\<p align="center"\>
\<img src="public/logo.png" alt="Yamu Travels Logo" width="200"/\>
\</p\>

**Yamu Travels** is an intelligent, full-stack web application that generates personalized travel itineraries using advanced AI models (OpenAI & Google Generative AI). Users can supply destinations, travel dates, and preferences to receive complete daily schedules, interactive maps, and downloadable travel plans.

-----

## 🚀 Features

  - **Intelligent Itinerary Generation:** Powered by the Vercel AI SDK, OpenAI, and Google Generative AI.
  - **Secure Authentication & Authorization:** Seamless login, registration, and role-based access control (Admin vs. User) handled by **Clerk**.
  - **Interactive Maps & Places:** Integration with `@react-google-maps/api` and Google Places Autocomplete for precise location search.
  - **Modern UI/UX:** Fully responsive design built with **Tailwind CSS**, **Shadcn UI** (Radix UI), **Flowbite React**, and **Framer Motion** for smooth animations.
  - **Real-Time Features:** Live updates and interactions powered by **Socket.io**.
  - **Secure Payments:** Integrated **Stripe** payment processing for premium features or bookings.
  - **Media Uploads:** Cloud image/file storage managed securely via **UploadThing**.
  - **Downloadable Itineraries:** Export your AI-generated travel plans directly to PDF using `html2canvas` and `jsPDF`.
  - **Admin Dashboard:** Protected admin routes to manage users, trips, and application data.

-----

## 🧠 Tech Stack

| Layer | Technologies |
| --- | --- |
| **Framework** | Next.js 15 (App Router), React 18 |
| **Styling & UI** | Tailwind CSS, Shadcn UI, Flowbite React, Ant Design |
| **Authentication**| Clerk (`@clerk/nextjs`) |
| **Database/ORM** | Prisma ORM |
| **AI Integration**| Vercel AI SDK, OpenAI API, Google Generative AI |
| **Payments** | Stripe (`@stripe/stripe-js`) |
| **Maps** | Google Maps API, React Google Places Autocomplete |
| **File Storage** | UploadThing |
| **Real-time** | Socket.io |

-----

## 🎯 Getting Started

### Prerequisites

  - Node.js (v18+ recommended)
  - npm, Yarn, or pnpm
  - API Keys for: Clerk, OpenAI, Google Maps, Stripe, and UploadThing.
  - A SQL Database (PostgreSQL, MySQL, etc.) for Prisma.

### Installation

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/udanpramodaya17/yamu_travels_ai_trip_planner_webapp.git
    cd Yamu_Travels_AI_Trip_Planner_WebApp/WebApp-AI_Trip_Planner-main
    ```

2.  **Install dependencies:**

    ```bash
    npm install
    ```

3.  **Set up Environment Variables:**
    Create a `.env` file in the root directory and add the necessary API keys and secrets:

    ```env
    # Database (Prisma)
    DATABASE_URL="postgresql://user:password@localhost:5432/yamutravels"

    # Clerk Authentication
    NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
    CLERK_SECRET_KEY="sk_test_..."

    # AI Providers
    OPENAI_API_KEY="sk-..."
    GOOGLE_GENERATIVE_AI_API_KEY="AIza..."

    # Google Maps
    NEXT_PUBLIC_GOOGLE_MAPS_API_KEY="AIza..."

    # Stripe
    NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_..."
    STRIPE_SECRET_KEY="sk_test_..."

    # UploadThing
    UPLOADTHING_SECRET="sk_live_..."
    UPLOADTHING_APP_ID="..."
    ```

4.  **Initialize the Database:**
    Push the Prisma schema to your database and generate the Prisma Client:

    ```bash
    npx prisma db push
    npx prisma generate
    ```

5.  **Start the development server:**

    ```bash
    npm run dev
    ```

6.  **Open your browser:**
    Navigate to `http://localhost:3000` to view the app.

-----

## 🔒 Role-Based Access Control (RBAC)

This application uses Clerk to handle role-based routing. Middleware (`middleware.js`) is configured to protect all routes starting with `/admin`. Only users with the `admin` role in their Clerk session metadata can access the admin dashboard. Standard users attempting to access these routes will be redirected.

-----

## 📦 Production Build & Deployment

This project is optimized for deployment on Vercel or any Next.js-compatible hosting provider.

1.  Build the application for production:
    ```bash
    npm run build
    ```
2.  Start the production server:
    ```bash
    npm run start
    ```

*(If deploying to Vercel, simply connect your GitHub repository and add your environment variables in the Vercel dashboard. The build commands will execute automatically).*

-----

## 🤝 Contributing

Contributions, issues, and feature requests are welcome\!

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

-----

## 📝 License

This project is licensed under the MIT License.

-----

## 🙏 Acknowledgements

  - Built using the [Vercel AI SDK](https://sdk.vercel.ai/docs) and [Next.js](https://nextjs.org/)
  - UI Components powered by [Shadcn UI](https://ui.shadcn.com/) and [Tailwind CSS](https://tailwindcss.com/)
  - Secure authentication by [Clerk](https://clerk.com/)
