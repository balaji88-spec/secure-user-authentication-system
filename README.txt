SECURE USER AUTHENTICATION SYSTEM
=================================

FEATURES
- User registration and login
- Password hashing with bcrypt
- Email OTP verification (6-digit OTP, 5-minute expiry)
- Forgot password and OTP-based password reset
- JWT authentication with configurable expiry
- Session invalidation on logout and password reset
- Role-based authorization (user/admin)
- Admin account list/dashboard
- Server-side input validation and API rate limiting
- MongoDB database using Mongoose

REQUIREMENTS
1. Install Node.js LTS.
2. Have MongoDB local service running OR create a MongoDB Atlas database.
3. Open this extracted project folder in VS Code.

RUN LOCALLY
1. Open VS Code Terminal > New Terminal.
2. Run: npm install
3. Copy .env.example and rename the copy to .env
4. Open .env and configure:
   - MONGO_URI: your MongoDB connection string
   - JWT_SECRET: a random secret with at least 32 characters
   - ADMIN_EMAIL and ADMIN_PASSWORD: choose your own admin login
5. Run: npm run dev
6. Open http://localhost:5000

OTP IN LOCAL DEMO MODE
If SMTP settings are blank, verification and reset OTPs are printed in the
VS Code terminal where the server is running. This is for local demonstration
only. Keep the terminal open and read the latest OTP there.

OPTIONAL REAL EMAIL DELIVERY
Fill SMTP_HOST, SMTP_PORT, SMTP_SECURE, SMTP_USER, SMTP_PASS and EMAIL_FROM
in .env using credentials from an email provider that permits SMTP sending.
Restart the server after changing .env.

ADMIN LOGIN
The admin account is created automatically on the first server start using
ADMIN_EMAIL and ADMIN_PASSWORD. Use those credentials on the normal login
screen. The admin role is assigned by the server, not by the registration form.

IMPORTANT
- Never upload .env to GitHub. It is ignored by .gitignore.
- Change the sample admin password and JWT secret before use.
- This is an educational project, not a production-ready identity service.
  For production, add HTTPS, CSRF protections appropriate to your token
  storage strategy, email delivery monitoring, stronger abuse controls,
  account lockout, secure cookie sessions and security review.
- OTPs are never shown in the browser; in local mode they are printed only
  in the server terminal.
