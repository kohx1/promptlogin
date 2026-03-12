



Create a complete production-ready authentication system for my web application using Supabase.

AUTHENTICATION FEATURES

1. Login Page
- Email and password fields
- Login button
- Show error message for incorrect credentials
- Remember user session with secure cookies
- Link to "Forgot Password"
- Link to "Create Account"

2. Register Page
- Name
- Email
- Password
- Confirm password
- Password strength validation
- Create account button
- Send email verification after registration

3. Forgot Password
- Input for email
- Send password reset link to the user email
- Show confirmation message after sending

4. Reset Password Page
- Allow user to set new password
- Confirm password field
- Validate password strength
- Update password securely

SOCIAL LOGIN

Add OAuth login options:
- Google login
- GitHub login

DATABASE

Use Supabase PostgreSQL database.

Create table: users

Fields:
- id (uuid primary key)
- name (text)
- email (unique)
- avatar_url (text)
- role (user/admin)
- created_at (timestamp)

SECURITY

Implement security best practices:
- Hash passwords securely
- Protect private routes
- Add rate limiting to login attempts
- Prevent brute force attacks
- Add CSRF protection
- Sanitize all inputs
- Use secure authentication tokens

SESSION MANAGEMENT

- Use secure cookies
- Automatically refresh session
- Logout functionality
- Auto logout after inactivity

EMAIL SYSTEM

Configure email templates for:
- Email verification
- Password reset
- Welcome email

ADMIN PANEL

Create an admin dashboard where admins can:
- View all users
- Delete users
- Change user roles
- Ban users

USER DASHBOARD

Authenticated users should see:
- Profile page
- Edit profile
- Upload avatar
- Change password
- Logout

UI DESIGN

- Modern UI
- Responsive design
- Dark mode
- Clean authentication pages

ERROR HANDLING

- Friendly error messages
- Loading states
- Success notifications

DEPLOYMENT READY

Ensure the app is production-ready with environment variables for API keys and secure configuration.
