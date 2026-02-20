# 🌲 The Wild Oasis | Hotel Management System

**The Wild Oasis** is a comprehensive internal management application designed for a boutique hotel. It allows hotel employees to manage bookings, cabins, and guests efficiently through a professional, data-driven dashboard.

---

## 🚀 Key Features

* **Dashboard Analytics:** Real-time statistics on recent bookings, sales, check-ins, and stay durations using interactive charts.
* **Booking Management:** Complete control over guest reservations—check-in, check-out, and booking deletion.
* **Cabin Inventory:** A dedicated interface to create, update, or delete cabins, including image uploads.
* **User Authentication:** Secure login for hotel staff with profile management (avatar uploads and password updates).
* **Check-in Workflow:** Add optional breakfast stays during check-in and confirm payments.
* **Dark Mode:** A fully integrated dark mode for a professional user experience.
* **Advanced Filtering:** Sort and filter bookings and cabins by status, capacity, or price.

## 🛠️ Tech Stack

* **Frontend:** [React](https://react.dev/) (Vite)
* **Styling:** [Styled Components](https://styled-components.com/) (CSS-in-JS)
* **Remote State:** [React Query](https://tanstack.com/query/latest) (TanStack Query) for powerful data fetching and caching.
* **Backend & Auth:** [Supabase](https://supabase.com/) (PostgreSQL Database & Storage).
* **Forms:** [React Hook Form](https://react-hook-form.com/) for efficient validation.
* **Charts:** [Recharts](https://recharts.org/) for data visualization.
* **Utilities:** `date-fns` for date manipulation and `react-hot-toast` for notifications.

## 📦 Getting Started

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/benoni-js/the-wild-oasis.git
    cd the-wild-oasis
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Environment Setup:**
    Create a `.env` file in the root directory and add your Supabase credentials:
    ```env
    VITE_SUPABASE_URL=your_supabase_url
    VITE_SUPABASE_KEY=your_supabase_anon_key
    ```

4.  **Run the application:**
    ```bash
    npm run dev
    ```
