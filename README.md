# EasyEstate

**Real Estate Web App with AI Integration** built with Python, Flask, SQLite3 and the Claude API.

EasyEstate is a digital marketplace for the Indian real estate market. Buyers can search and filter property listings, and sellers can list properties with the help of AI. The app also sends automated email notifications, includes a secure admin panel, and shows a price analytics dashboard built with Chart.js.

> Mini project for BCA (Semester 4), Alva's College (Autonomous), Moodbidri, under the guidance of Mr. Sagar Rai.

## Screenshots

### Splash screen
![Splash screen](images/01-splash-screen.png)

### Login page
![Login page](images/02-login-page.png)

### Property shop
Search by title or location, and filter by type, bedrooms and price range.

![Property shop](images/03-property-shop.png)

### Seller panel with AI
Sellers list a property in about two minutes, with AI helping to write the description, suggest a fair price and find similar listings.

![Seller panel with AI](images/04-seller-panel-ai.png)

### Analytics dashboard
Average property price per area. Teal bars show prices above the overall average.

![Analytics dashboard](images/05-analytics-dashboard.png)

### Admin panel
![Admin panel](images/06-admin-panel.png)

### Automated emails
When a buyer registers interest in a property, they receive a confirmation email with a registration number, the property details, the owner's contact details and the next steps.

![Email confirmation](images/07-email-confirmation.png)

![Email property details](images/08-email-property-details.png)

![Email owner details](images/09-email-owner-details.png)

## Features

- **User accounts:** registration, login and logout, with a welcome email on sign-up
- **Property browsing:** search by title or location, filter by type, bedrooms and price, sort listings, and open a detail view with an image carousel
- **Seller panel with AI:** AI-generated property descriptions through the Claude API, plus price prediction, similar-property suggestions and price checks
- **Image upload:** property photos are stored securely with Werkzeug's `secure_filename`
- **Buyer interest registration:** generates a unique registration number and emails the buyer the property and owner details
- **Admin panel:** view and search messages, properties and users, delete messages, and a 30-second lockout after 3 failed login attempts
- **Analytics dashboard:** Chart.js stacked bar chart of average price per area, refreshed automatically
- **Indian currency formatting:** prices shown in Lakhs and Crores

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, Flask-CORS |
| Database | SQLite3 |
| Frontend | HTML5, CSS3, JavaScript (ES6), Jinja2 |
| Charts | Chart.js |
| AI | Claude API (Anthropic) |
| Email | smtplib with Gmail SMTP (SSL, port 465) |

## Architecture

EasyEstate follows the MVC pattern:

- **Model:** SQLite3 database (`easyestate.db`, created automatically on first run)
- **View:** HTML templates rendered with Jinja2
- **Controller:** Flask routes in `app.py`

### Database tables

| Table | Purpose |
|---|---|
| `users` | Registered accounts (name, unique email, phone, password) |
| `properties` | Listings (seller details, title, location, type, price, bedrooms, bathrooms, description, images) |
| `contacts` | Messages sent through the contact form |

## Project Structure

```
EasyEstate/
├── app.py             # Flask app: routes, database, emails, AI
├── requirements.txt   # Python dependencies
├── templates/         # HTML pages
├── static/            # CSS, JS and uploaded images
├── images/            # Screenshots used in this README
└── .gitignore
```

## Getting Started

### Prerequisites

- Python 3.9 or higher
- An [Anthropic API key](https://console.anthropic.com/) for the AI features
- A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833) for sending emails

### Installation

1. Clone the repository

   ```bash
   git clone https://github.com/kirthana739/EasyEstate.git
   cd EasyEstate
   ```

2. Create and activate a virtual environment (optional)

   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```

3. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

4. Add your own credentials: Anthropic API key, Gmail address and App Password, and admin login. Use environment variables or a local file that is listed in `.gitignore`, and never commit real passwords or keys.

5. Run the app

   ```bash
   python app.py
   ```

6. Open `http://127.0.0.1:5000` in your browser

## Main Routes

| Route | Page |
|---|---|
| `/` | Splash screen |
| `/loginpage`, `/registerpage` | Login and registration |
| `/shop` | Property browsing |
| `/seller` | Seller panel with AI |
| `/bargraph` | Analytics dashboard |
| `/contact` | Contact form |
| `/admin/login` | Admin login (messages, properties, users) |

## Testing

15 manual test cases covering registration, login, AI description, property listing, image upload, buyer interest, admin login and lockout, analytics, contact form and search all passed.

## Known Limitations and Future Scope

- Hash passwords with bcrypt (currently stored as plain text)
- Add CSRF protection and server-side rate limiting on login
- Replace hardcoded email links with the deployed site URL
- Move from SQLite3 to PostgreSQL for production
- Let sellers view, edit and delete their own listings
- Add email verification (OTP) on registration
- Google Maps integration, Razorpay deposits, and a mobile app
- Property reviews and ratings

## Author

**Kirthana Ganesh Kunder**
- GitHub: [@kirthana739](https://github.com/kirthana739)
- LinkedIn: [kirthana-ganesh-kunder](https://www.linkedin.com/in/kirthana-ganesh-kunder)
