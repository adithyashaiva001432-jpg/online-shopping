Online Shopping (Django)

Project overview
This is a simple Django-based online shopping example. The project uses SQLite (`db.sqlite3`) and includes templates, static assets, and sample data/migrations.

Prerequisites
- Python 3.8+ (macOS: use `python3` if `python` points to Python 2)
- pip
- (optional) virtualenv or venv

Setup
1. Extract or clone the project and open a terminal in the project root (where `manage.py` lives).
2. (Optional but recommended) Create and activate a virtual environment:
	- macOS / Linux:
	  python3 -m venv venv
	  source venv/bin/activate
	- Windows (PowerShell):
	  python -m venv venv
	  .\\venv\\Scripts\\Activate.ps1
3. Install dependencies:
	pip install -r requirement.txt
	(Note: the dependency file in this repo is `requirement.txt`.)
4. Apply database migrations:
	python manage.py migrate
5. (Optional) Create a superuser for the Django admin:
	python manage.py createsuperuser
6. Run the development server:
	python manage.py runserver
7. Open the app in your browser:
	http://127.0.0.1:8000/

Admin login (example credentials included in the original project)
- username: Admin
- password: 123

Notes
- The project includes an existing `db.sqlite3`. If you want a fresh database, delete `db.sqlite3` before running `migrate`.
- Static files are in the `static/` folder and product images in `static/product_image/`.

Pushing to GitHub
If you haven't already pushed this repository to GitHub, you can run:
  git init
  git add .
  git commit -m "Initial commit"
  git branch -M main
  git remote add origin https://github.com/adithyashaiva001432-jpg/online-shopping.git
  git push -u origin main

Need help?
If you'd like, I can add a `.gitignore` (recommended), update dependencies, or push to a different repo/branch for you.

Enjoy!