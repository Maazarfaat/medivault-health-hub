# MediVault: A Smart Medicine Lifecycle Management System

MediVault is a smart healthcare management platform that helps people track medicine expiry dates, follow prescribed schedules, and stay connected with pharmacies, hospitals, and diagnostic centers in one place.

Many people store medicines without tracking expiry dates, dosage timings, or stock levels, which leads to health risks and wastage. MediVault brings these pieces into a single digital ecosystem.

## Features

- **Expiry tracking:** Medicines are automatically classified as safe, expiring soon, or expired.
- **QR-based entry:** Add medicines by scanning a QR code, which captures manufacturing and expiry details.
- **Manual entry:** Add medicines by hand when a QR code isn't available.
- **Daily reminders:** Notifications for medication intake and expiry warnings.
- **Adherence score:** Doses marked as taken are used to calculate a patient adherence score.
- **Low stock alerts and restock requests:** Users can request restocks when quantities run low.
- **Pharmacy billing integration:** Pharmacies can update medicine records through billing.
- **Blood test booking and digital reports:** Book diagnostic tests and access reports online.
- **Role-based dashboards:** Separate views for patients, pharmacies, hospitals, and diagnostic centers.

## Who It's For

- **Patients:** track medicines, reminders, and adherence.
- **Pharmacies:** manage inventory, restock requests, and billing.
- **Hospitals:** maintain patient medication records.
- **Diagnostic centers:** manage test bookings and share reports.

## How It Works

1. Users log in and are taken to a dashboard based on their role.
2. Medicines are added manually or by scanning a QR code.
3. The system stores the data and categorizes each medicine by expiry date.
4. Reminders are scheduled, and dose confirmations feed the adherence score.
5. Pharmacies, users, and diagnostic centers interact through the shared backend in real time.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend:** Supabase
- **Database:** PostgreSQL

## Getting Started

### Prerequisites

- Node.js and npm ([install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating))

### Installation

```sh
# 1. Clone the repository
git clone https://github.com/Maazarfaat/medivault-health-hub.git

# 2. Go to the project folder
cd medivault-health-hub

# 3. Install dependencies
npm i

# 4. Add your environment variables (Supabase URL and key), e.g. in a .env file
#    VITE_SUPABASE_URL=your-supabase-url
#    VITE_SUPABASE_ANON_KEY=your-anon-key

# 5. Start the development server
npm run dev
```

## Limitations

- Accuracy depends on the data users enter, including QR code data.
- Real-time sync requires an internet connection, which may limit use in low-connectivity areas.
- Not yet integrated with hospital management systems or electronic health records.

## Future Scope

- AI-based predictions, such as suggested medicine schedules and detection of irregular adherence
- Multilingual support and offline functionality
- Deeper integration with hospitals and insurance systems
- Wearable device support for real-time health monitoring
- Advanced analytics dashboards

## Team

- Mohammed Maaz Arfaat (24881A1245)
- Mohammad Farhan Arshad (24881A1244)
- S. Aniket (24881A1203)
