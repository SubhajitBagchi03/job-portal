# Hiringo - Land Your Dream Job

Hiringo is a modern, full-stack job portal designed to connect talented job seekers with innovative employers. Built with a focus on user experience and performance, the platform features a responsive, dynamic UI and robust, secure data management.

Whether you're looking for your next career move or searching for the perfect candidate to join your team, Hiringo provides the tools you need.

## Features

- **For Job Seekers**: Search, filter, and apply for jobs. Track the status of your applications in real-time.
- **For Employers**: Post detailed job listings, manage incoming applications, and find top talent effortlessly.
- **Dynamic UI**: A beautiful, dark-themed responsive interface featuring dynamic scroll-linked animations.
- **Secure Authentication**: Robust user management with distinct roles for seekers and recruiters.

## Tech Stack

The project relies on a modern React ecosystem:

- **Frontend Framework**: [React.js](https://reactjs.org/) powered by [Vite](https://vitejs.dev/) for lightning-fast builds
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) with a custom design system and [Shadcn UI](https://ui.shadcn.com/) components
- **Animations**: [GSAP (GreenSock)](https://gsap.com/) and ScrollTrigger for buttery smooth, scroll-linked hero animations
- **Authentication**: [Clerk](https://clerk.dev/) handling complex auth flows and user metadata (roles)
- **Database & Storage**: [Supabase](https://supabase.com/) for PostgreSQL relations, RLS, and secure asset storage (logos, resumes)

## Prerequisites

Before you begin, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v16.x or higher)
- A Clerk account equipped with a Publishable Key
- A Supabase project with database configured and an Anonymous Key

## Getting Started

1. **Clone the repository:**

   ```bash
   git clone https://github.com/SubhajitBagchi03/job-portal.git
   cd job-portal/job-portal-master
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env` file in the `job-portal-master` directory (you can copy `.env.example` if available) and add your keys:

   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```
   The application will be running at `http://localhost:5173/`.

## License

This project is open-source and available under the MIT License.
