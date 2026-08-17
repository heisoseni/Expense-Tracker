A personal expense tracking web application built with Python, Flask, SQLite, and Chart.js.

Features
- Add, edit, and delete expenses
- Filter expenses by category and date
- View spending summaries and charts (pie chart & bar chart)
- Export data to CSV
- Clean and modern UI with Tailwind CSS

Technologies Used
- Python
- Flask
- SQLAlchemy + SQLite
- Chart.js
- Tailwind CSS

What I Learned
- Building a full CRUD application with Flask
- Working with databases using SQLAlchemy
- Handling forms, validation, and flash messages
- Creating interactive charts
- Structuring a Flask project properly

How to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/heisoseni/Expense-Tracker.git
   cd expense-tracker
2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   venv\Scripts\activate        # On Windows
   
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   
4. Run the app:
   ```bash
   flask run

5. Open your browser and go to: http://127.0.0.1:5000

Project Status
Completed as a learning project based on a guided tutorial, with full understanding of the code and structure.

Future Improvements
- Add user authentication
- Add monthly budget limits
- Improve mobile responsiveness
