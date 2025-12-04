# 💰 Personal Finance Manager

A modern, full-stack budget tracking and financial analytics application built with Django, PostgreSQL, and a stunning glassmorphism UI.

![Finance Manager](https://img.shields.io/badge/Django-4.2.7-green) ![Python](https://img.shields.io/badge/Python-3.8+-blue) ![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Features

### 📊 **Dashboard & Analytics**
- Real-time financial overview with beautiful charts
- Interactive spending trends (Line Chart)
- Category breakdown visualization (Doughnut Chart)
- Monthly income, expenses, and balance tracking

### 💳 **Transaction Management**
- Add, edit, and delete income/expense transactions
- Advanced filtering by type, category, and date range
- Categorized transactions with custom icons and colors
- Transaction history with detailed view

### 🎯 **Budget Planning**
- Create monthly budgets per category
- Real-time budget vs actual spending comparison
- Visual progress bars with warning indicators
- Overspending alerts

### 🏆 **Financial Goals**
- Set and track savings goals
- Progress visualization
- Deadline tracking
- Status management (Active/Completed/Cancelled)

### 📅 **Bill Reminders**
- Recurring bill management
- Due date tracking
- Overdue notifications
- Payment status tracking

### 📥 **Export & Reports**
- Export transactions to CSV
- Generate PDF reports with professional formatting
- Customizable date ranges

## 🎨 Design Highlights

- **Dark Theme**: Stunning dark mode with vibrant accent colors
- **Glassmorphism**: Modern glass-effect cards with backdrop blur
- **Smooth Animations**: Engaging transitions and hover effects
- **Responsive Design**: Perfect on desktop, tablet, and mobile
- **Chart Visualizations**: Interactive Chart.js graphs

## 🛠️ Tech Stack

### Backend
- **Django 4.2.7** - Python web framework
- **SQLite** - Database (easily switchable to PostgreSQL)
- **Django ORM** - Database operations
- **ReportLab** - PDF generation
- **Pandas** - CSV export

### Frontend
- **HTML5, CSS3, JavaScript**
- **Bootstrap 5** - Responsive framework
- **Chart.js** - Data visualization
- **Font Awesome** - Icons
- **Google Fonts (Inter)** - Typography

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Installation

1. **Clone or download the project**
   ```bash
   cd new_project
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run database migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

4. **Load default categories**
   ```bash
   python manage.py load_default_categories
   ```

5. **Create a superuser (admin account)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

7. **Open your browser**
   Navigate to `http://127.0.0.1:8000/`

## 📁 Project Structure

```
new_project/
├── finance/                 # Main app
│   ├── models.py           # Database models
│   ├── views.py            # View functions
│   ├── forms.py            # Form classes
│   ├── urls.py             # URL routing
│   ├── admin.py            # Admin configuration
│   └── utils.py            # Helper functions
├── finance_manager/        # Project settings
│   ├── settings.py         # Configuration
│   └── urls.py             # Main URL config
├── templates/              # HTML templates
│   ├── base.html          # Base template
│   ├── auth/              # Login, Register
│   └── finance/           # App templates
├── static/                 # Static files
│   ├── css/
│   │   └── style.css      # Custom styles
│   └── js/
│       └── main.js        # Custom JavaScript
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## 🎯 Usage Guide

### 1. Register & Login
- Create an account with your details
- Optionally add monthly income

### 2. Add Transactions
- Click "Add Transaction" on dashboard
- Select type (Income/Expense)
- Choose category, amount, and date
- Add optional description

### 3. Set Budgets
- Navigate to "Budgets"
- Create monthly budget for categories
- Monitor spending with progress bars
- Get alerts when nearing limits

### 4. Create Financial Goals
- Go to "Goals"
- Set target amount and deadline
- Update progress regularly
- Track completion percentage

### 5. Manage Bill Reminders
- Add recurring bills
- Set due dates and frequency
- Mark as paid when completed
- Track upcoming and overdue bills

### 6. View Analytics
- Dashboard shows spending trends
- Category breakdown in pie chart
- Monthly comparison graphs
- Budget vs actual analysis

### 7. Export Data
- Export transactions to CSV (Excel)
- Generate PDF reports
- Filter by date range

## 🔧 Configuration

### Database
By default, the project uses **SQLite** for easy setup. To switch to **PostgreSQL**:

1. Install PostgreSQL and psycopg2-binary
2. Update `settings.py`:
   ```python
   DATABASES = {
       'default': {
           'ENGINE': 'django.db.backends.postgresql',
           'NAME': 'your_db_name',
           'USER': 'your_db_user',
           'PASSWORD': 'your_password',
           'HOST': 'localhost',
           'PORT': '5432',
       }
   }
   ```

## 📊 Default Categories

### Income
- 💼 Salary
- 💻 Freelance
- 📈 Investment
- 🏢 Business
- 💰 Other Income

### Expenses
- 🍔 Food & Dining
- 🚗 Transportation
- 🛍️ Shopping
- 🎬 Entertainment
- 💡 Bills & Utilities
- 🏥 Healthcare
- 📚 Education
- 🏠 Rent
- 📌 Other

## 🚢 Deployment

This project is ready to deploy on:
- **Heroku**
- **Railway**
- **Render**
- **PythonAnywhere**
- **AWS/GCP/Azure**

### Deployment Checklist
1. Set `DEBUG = False` in production
2. Configure `ALLOWED_HOSTS`
3. Use PostgreSQL database
4. Set up environment variables
5. Collect static files: `python manage.py collectstatic`
6. Use a production server (Gunicorn, uWSGI)

## 🤝 Contributing

This project is perfect for:
- Adding more chart types
- Implementing email notifications
- Adding budget categories
- Enhancing export formats
- Mobile app integration
- Multi-currency support

## 📝 License

This project is open source and available for portfolio use.

## 👨‍💻 Author

Built with ❤️ for showcasing full-stack development skills.

## 🎓 Perfect for

- **Fresher Portfolios** - Demonstrates full-stack capabilities
- **Resume Projects** - Production-ready application
- **Interview Demos** - Beautiful UI and clean code
- **Learning Django** - Well-structured and documented

## 📞 Support

For questions or issues, check the code comments and documentation.

---

**⭐ Star this project if you find it helpful!**

Built with Django 🐍 | Designed with love 💜 | Powered by caffeine ☕
