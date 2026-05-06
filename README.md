# Spendly - Expense Tracking Application

A full-stack expense tracking application built with **Next.js**, **Express**, and **MongoDB**. Spendly helps users manage their finances by tracking expenses, organizing them into categories, and visualizing spending patterns through analytics.

## 🌟 Features

- **User Authentication**: Secure signup and login with JWT tokens
- **Expense Management**: Create, read, update, and delete expenses
- **Category Management**: Organize expenses with custom categories
- **Analytics Dashboard**: Visualize spending patterns with charts and insights
- **Password Reset**: Secure password reset via email verification
- **User Profile**: Manage user account information and settings
- **Dark Mode**: Built-in dark/light theme support
- **Responsive Design**: Mobile-friendly interface with Tailwind CSS
- **Form Validation**: Client and server-side validation with Zod

## 🏗️ Project Structure

```
spendly/
├── backend/                    # Express.js server
│   ├── config/                # Database configuration
│   ├── controllers/           # Route controllers
│   ├── middleware/            # Authentication & other middleware
│   ├── models/                # MongoDB schemas
│   ├── routes/                # API routes
│   ├── utils/                 # Helper functions (JWT, Email)
│   ├── index.ts               # Server entry point
│   ├── package.json
│   └── tsconfig.json
│
└── Frontend/                   # Next.js client
    ├── app/                   # App router structure
    │   ├── auth/             # Authentication pages
    │   ├── dashboard/        # Protected dashboard routes
    │   └── globals.css
    ├── components/            # Reusable React components
    │   ├── dashboard/        # Dashboard-specific components
    │   └── ui/               # shadcn/ui components
    ├── hooks/                # Custom React hooks
    ├── lib/                  # Utility functions & API client
    ├── public/               # Static assets
    ├── store/                # Redux store configuration
    └── styles/               # Global styles
```

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Email Service**: Nodemailer
- **Validation**: Zod
- **CORS**: Enabled for frontend integration

### Frontend
- **Framework**: Next.js 16.2.0
- **UI Library**: React 19.2.4
- **State Management**: Redux Toolkit
- **Styling**: Tailwind CSS
- **Component Library**: shadcn/ui with Radix UI
- **Forms**: React Hook Form
- **Charts**: Recharts
- **Validation**: Zod
- **Theme**: next-themes (Dark/Light mode)
- **Icons**: Lucide React
- **Notifications**: Sonner

## 📋 Prerequisites

- Node.js (v18 or higher)
- npm or yarn package manager
- MongoDB (local or MongoDB Atlas cloud)
- Git

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/spendly.git
cd spendly
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file with the following variables:
# MONGO_URI=your_mongodb_connection_string
# JWT_SECRET=your_jwt_secret_key
# EMAIL_USER=your_email@gmail.com
# EMAIL_PASSWORD=your_app_specific_password
# FRONTEND_URL=http://localhost:3000

# Start development server
npm run dev
```

The backend server will run on `http://localhost:5000` (or your configured port).

### 3. Frontend Setup

```bash
cd Frontend

# Install dependencies
npm install

# Create .env.local file if needed:
# NEXT_PUBLIC_API_URL=http://localhost:5000

# Start development server
npm run dev
```

The frontend will run on `http://localhost:3000`.

## 📚 Available Scripts

### Backend

```bash
npm run dev    # Start development server with hot reload
npm run build  # Compile TypeScript to JavaScript
npm start      # Run production build
```

### Frontend

```bash
npm run dev    # Start Next.js development server
npm run build  # Build for production
npm start      # Start production server
npm run lint   # Run ESLint
```

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password` - Reset password with token

### Expenses
- `GET /api/expenses` - Get all expenses (protected)
- `POST /api/expenses` - Create new expense (protected)
- `PUT /api/expenses/:id` - Update expense (protected)
- `DELETE /api/expenses/:id` - Delete expense (protected)

### Categories
- `GET /api/categories` - Get all categories (protected)
- `POST /api/categories` - Create category (protected)
- `PUT /api/categories/:id` - Update category (protected)
- `DELETE /api/categories/:id` - Delete category (protected)

## 🔐 Authentication Flow

1. User registers with email and password
2. Password is hashed with bcryptjs
3. JWT token is generated and sent to client
4. Token is stored in localStorage or secure cookie
5. Protected routes verify JWT token via middleware
6. Password reset uses email verification tokens

## 📊 Database Models

### User
- Email (unique)
- Password (hashed)
- Full name
- Created at timestamp

### Expense
- User reference
- Category reference
- Amount
- Description
- Date
- Created/Updated timestamps

### Category
- User reference
- Category name
- Color/Icon
- Created/Updated timestamps

### PasswordResetToken
- User reference
- Reset token (unique)
- Expiration time

## 🎨 UI/UX Features

- **Component Library**: Pre-built shadcn/ui components for consistent design
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Dark Mode**: Toggle between light and dark themes
- **Form Validation**: Real-time form validation with React Hook Form
- **Responsive Layout**: Mobile, tablet, and desktop support
- **Toast Notifications**: User feedback with Sonner toast library

## 🔒 Security Features

- Password hashing with bcryptjs
- JWT-based authentication
- Protected API routes with middleware
- Email verification for password reset
- CORS configuration for cross-origin requests
- Input validation on both client and server

## 🚢 Deployment

### Backend Deployment (e.g., Heroku, Render, Railway)
1. Build: `npm run build`
2. Set environment variables
3. Deploy with start command: `npm start`

### Frontend Deployment (e.g., Vercel, Netlify)
1. Connect repository to Vercel
2. Set `NEXT_PUBLIC_API_URL` environment variable
3. Deploy automatically on push

## 📝 Environment Variables

### Backend (.env)
```
MONGO_URI=mongodb+srv://user:password@cluster.mongodb.net/spendly
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRE=7d
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
FRONTEND_URL=http://localhost:3000
PORT=5000
NODE_ENV=development
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📖 Development Tips

- **State Management**: Use Redux for global state (auth, expenses, categories)
- **API Calls**: Use the API client in `Frontend/lib/api.ts`
- **Custom Hooks**: Check `Frontend/hooks/` for reusable logic
- **Component Props**: Use TypeScript for type safety

## 🐛 Troubleshooting

### MongoDB Connection Error
- Verify MongoDB URI in .env
- Check firewall/network settings
- Ensure MongoDB service is running

### JWT Token Errors
- Clear browser cookies/localStorage
- Regenerate JWT_SECRET
- Check token expiration settings

### CORS Issues
- Verify FRONTEND_URL in backend .env
- Check CORS middleware configuration in Express

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 💬 Support

For support, email support@spendly.com or open an issue on GitHub.

---

**Happy Spending! 💰**
