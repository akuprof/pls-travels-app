# Fleet Driver Management System

A comprehensive fleet and driver management solution built with Next.js 14, Supabase, and Tailwind CSS.

## Features

### 🔐 Authentication & Authorization
- Email OTP login with Supabase Auth
- Role-based access control (Admin, Dispatcher, Driver)
- Protected routes with role guards
- Automatic redirects based on user role

### 🚗 Driver Portal
- **Dashboard**: Overview of trips, earnings, and expenses
- **Trip Management**: Add new trips with pickup/drop locations, fare, and distance
- **Expense Tracking**: Submit expenses with bill uploads (fuel, toll, parking, repair, other)
- **Payout History**: View payment periods and net payables

### 👨‍💼 Admin Portal
- **Dashboard**: Fleet overview with alerts for expiring documents
- **Driver Management**: View all drivers with license expiry alerts
- **Vehicle Management**: Manage fleet with insurance/fitness expiry tracking
- **Trip Monitoring**: View all trips with filtering and CSV export
- **Expense Analysis**: Review all expenses with bill previews
- **Payout Management**: Process driver payouts and mark as paid

### 📊 Advanced Features
- **Real-time Updates**: Live data synchronization
- **File Upload**: Bill/receipt storage with Supabase Storage
- **CSV Export**: Download trip and expense reports
- **Mobile Responsive**: Works seamlessly on all devices
- **Document Alerts**: Automatic notifications for expiring licenses and vehicle documents

## Tech Stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS
- **Backend**: Supabase (PostgreSQL, Auth, Storage, RLS)
- **Deployment**: Vercel-ready
- **Authentication**: Supabase Auth with OTP
- **Database**: PostgreSQL with Row Level Security (RLS)

## Database Schema

### Core Tables
- `profiles`: User profiles with roles
- `drivers`: Driver information and license details
- `vehicles`: Fleet vehicles with document expiry tracking
- `trips`: Trip records with pickup/drop locations
- `expenses`: Expense tracking with bill uploads
- `payouts`: Driver payment management

### Security
- Row Level Security (RLS) policies for data protection
- Role-based access control
- Secure file uploads with validation

## Getting Started

### Prerequisites
- Node.js 18+ 
- Supabase account
- Vercel account (for deployment)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd fleet-driver-management
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env.local` file:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Set up Supabase Database**
   - Create a new Supabase project
   - Run the SQL schema (see `database-schema.sql`)
   - Set up storage buckets for bills
   - Configure RLS policies

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Database Setup

### 1. Create Tables
Run the following SQL in your Supabase SQL editor:

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Profiles table
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  full_name TEXT NOT NULL,
  phone TEXT,
  role TEXT NOT NULL CHECK (role IN ('admin', 'dispatcher', 'driver')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Drivers table
CREATE TABLE drivers (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  license_no TEXT NOT NULL UNIQUE,
  license_expiry DATE NOT NULL,
  status TEXT DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'suspended')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Vehicles table
CREATE TABLE vehicles (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  reg_no TEXT NOT NULL UNIQUE,
  model TEXT NOT NULL,
  insurance_expiry DATE NOT NULL,
  fitness_expiry DATE NOT NULL,
  status TEXT DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'maintenance')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Trips table
CREATE TABLE trips (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  date DATE NOT NULL DEFAULT CURRENT_DATE,
  pickup TEXT NOT NULL,
  drop_location TEXT NOT NULL,
  fare DECIMAL(10,2) NOT NULL,
  distance DECIMAL(8,2),
  driver_id UUID REFERENCES drivers(id) NOT NULL,
  vehicle_id UUID REFERENCES vehicles(id) NOT NULL,
  status TEXT DEFAULT 'completed' CHECK (status IN ('completed', 'cancelled', 'pending')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Expenses table
CREATE TABLE expenses (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  trip_id UUID REFERENCES trips(id),
  driver_id UUID REFERENCES drivers(id) NOT NULL,
  vehicle_id UUID REFERENCES vehicles(id) NOT NULL,
  type TEXT NOT NULL CHECK (type IN ('fuel', 'toll', 'parking', 'repair', 'other')),
  amount DECIMAL(10,2) NOT NULL,
  bill_url TEXT,
  description TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Payouts table
CREATE TABLE payouts (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  driver_id UUID REFERENCES drivers(id) NOT NULL,
  period_start DATE NOT NULL,
  period_end DATE NOT NULL,
  gross DECIMAL(10,2) NOT NULL DEFAULT 0,
  advances DECIMAL(10,2) NOT NULL DEFAULT 0,
  expenses_deducted DECIMAL(10,2) NOT NULL DEFAULT 0,
  net_payable DECIMAL(10,2) NOT NULL DEFAULT 0,
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'paid', 'cancelled')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 2. Enable RLS and Create Policies
```sql
-- Enable RLS on all tables
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE drivers ENABLE ROW LEVEL SECURITY;
ALTER TABLE vehicles ENABLE ROW LEVEL SECURITY;
ALTER TABLE trips ENABLE ROW LEVEL SECURITY;
ALTER TABLE expenses ENABLE ROW LEVEL SECURITY;
ALTER TABLE payouts ENABLE ROW LEVEL SECURITY;

-- Create RLS policies (see full schema for complete policies)
```

### 3. Set up Storage
```sql
-- Create storage buckets
INSERT INTO storage.buckets (id, name, public) VALUES 
('bills', 'bills', true);

-- Create storage policies
CREATE POLICY "Users can upload bills" ON storage.objects FOR INSERT WITH CHECK (
  bucket_id = 'bills' AND 
  EXISTS (SELECT 1 FROM profiles WHERE profiles.id = auth.uid())
);
```

## Deployment

### Deploy to Vercel

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Deploy on Vercel**
   - Connect your GitHub repository to Vercel
   - Add environment variables in Vercel dashboard
   - Deploy automatically

### Environment Variables for Production
- `NEXT_PUBLIC_SUPABASE_URL`: Your Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Your Supabase anon key

## Usage

### For Drivers
1. Login with email OTP
2. View dashboard with trip and expense summaries
3. Add new trips with pickup/drop locations
4. Submit expenses with bill uploads
5. View payout history

### For Admins/Dispatchers
1. Login with admin credentials
2. Monitor fleet dashboard with alerts
3. Manage drivers and vehicles
4. Review all trips and expenses
5. Process driver payouts
6. Export data to CSV

## API Endpoints

- `GET /api/trips` - Get all trips
- `POST /api/trips` - Create new trip
- `GET /api/expenses` - Get all expenses
- `POST /api/expenses` - Create new expense
- `POST /api/payouts/[id]/pay` - Mark payout as paid
- `GET /api/health` - Health check

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Create an issue in the GitHub repository
- Contact the development team

## Roadmap

- [ ] Real-time notifications
- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] Integration with GPS tracking
- [ ] Automated payout calculations
- [ ] Multi-language support
#   p l s - t r a v e l s - a p p  
 