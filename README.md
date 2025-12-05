Use Gitbash to run the following commands:

running the environmant -
source .venv/Scripts/activate
source .vemv/Scripts/activate /* newer */ 
or
source D:/learn/hospital-booking/.vemv/Scripts/activate

running the code:
python manage.py runserver

Links to open the system after running
http://127.0.0.1:8000/
localhost:8000/
  http://127.0.0.1:8000/admin/
localhost:8000/admin/




/*
Command Summary
*/
# 1. Activate virtual environment
source .vemv/Scripts/activate

# 2. Install dependencies (if needed)
pip install -r requirements.txt

# 3. Run migrations (first time)
python manage.py migrate

# 4. Start server
python manage.py runserver