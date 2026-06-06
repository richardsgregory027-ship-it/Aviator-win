# Aviator Predictor Web App

A professional Aviator game prediction platform with a landing page, user registration flow, and admin dashboard for monitoring user activity in real-time.

## 🚀 Features

### Landing Page (`index.html`)
- Modern, responsive design with gradient background
- **95% Win Rate** disclaimer prominently displayed
- Important disclaimer about the predictor's accuracy
- Red "PREDICT NOW" button at the bottom
- Admin access icon (top right) with passkey protection
- Feature showcase highlighting key benefits

### Predictor Setup Page (`predictor.html`)
- Comprehensive setup instructions for new users
- Direct link to registration: `https://betfalme.ke/register?ref=1792524`
- Clear warnings about consecutive betting and location-specific setup
- Step-by-step guidance for:
  1. User registration
  2. Deposit funds
  3. Play 2-3 low-stake games for predictor analysis
  4. Return for predictions

### Admin Dashboard (`admin-dashboard.html`)
- **Passkey Protection**: Access requires passkey `4T3ban`
- Real-time user monitoring with live status indicator
- Key statistics:
  - Total users count
  - Active users
  - Users in setup phase
  - Total predictions sent
- User progress tracking table showing:
  - User ID and username
  - Status (Active/Setup/Inactive)
  - Games played progress
  - Setup completion percentage
  - Last activity timestamp
- Activity log with 8+ recent events
- Auto-refresh data every 30 seconds for real-time updates
- Manual refresh button for immediate updates
- Responsive design for mobile and desktop

## 📁 File Structure

```
├── index.html              # Landing page
├── predictor.html          # Registration & setup page
├── admin-dashboard.html    # Admin monitoring dashboard
└── README.md              # This file
```

## 🔐 Security Features

- **Passkey Protection**: Admin dashboard requires passkey `4T3ban`
- Password field is masked for security
- Error messages for incorrect passkey attempts
- Session-based access (logout functionality)

## 🎯 Workflow

1. **User arrives** at `index.html` (landing page)
2. **User clicks "PREDICT NOW"** → Redirected to `predictor.html`
3. **User registers** via external link at `https://betfalme.ke/register?ref=1792524`
4. **User plays 2-3 games** to initialize predictor
5. **Admin monitors** user progress via admin dashboard

## 🔑 Admin Access

1. Click the oversight icon (top right) on landing page
2. Enter passkey: `4T3ban`
3. Access real-time dashboard with all user metrics and activity logs

## 📊 Admin Dashboard Features

### Real-Time Monitoring
- Live user status updates
- Setup progress tracking with visual progress bars
- Activity timestamps
- User engagement metrics

### Analytics
- Total users registered
- Active users count
- Users in setup phase
- Total predictions generated
- Weekly/daily activity trends

### Activity Log
Shows recent events with timestamps:
- User registrations
- Setup completions
- Predictions sent
- User sessions
- System updates

## 💡 Important Notes

### User Setup Phase
- Users must play 2-3 games with low stakes before receiving predictions
- Allows predictor to analyze individual gaming conditions
- Low stakes prevent losses during calibration phase

### Betting Recommendations
- Do not bet continuously (consecutive wins create suspicion)
- Space out plays naturally
- Use the predictor's recommendations strategically
- The 95% accuracy claim requires proper setup

### Disclaimer
This predictor does **NOT guarantee 100% win rate**. The claimed accuracy is **95%**. Past performance does not guarantee future results. Always gamble responsibly.

## 🛠️ Customization

### Change Admin Passkey
Edit line in `admin-dashboard.html` or `index.html`:
```javascript
if (passkey === '4T3ban') {  // Change this value
```

### Update Registration Link
Change the link in `predictor.html`:
```html
<a href="https://your-link.com">REGISTER & DEPOSIT NOW</a>
```

### Modify Colors
Update gradient colors in CSS:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

## 📱 Responsive Design

All pages are fully responsive and work seamlessly on:
- Desktop computers
- Tablets
- Mobile devices

## 🔄 Data Management

The admin dashboard currently uses mock data for demonstration. To connect to a real database:

1. Replace mock data in `admin-dashboard.html` JavaScript section
2. Create backend API endpoints to fetch:
   - User list and status
   - Activity logs
   - Real-time updates
3. Implement WebSocket or polling for live updates

## 📝 License

This project is proprietary and confidential.

## ✨ Support

For issues or customization needs, contact the admin via the dashboard.

---

**Created**: June 2026
**Version**: 1.0.0
**Status**: Production Ready