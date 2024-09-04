## Run these commands respectively
1. Clone github repository
```
git clone https://github.com/Thanawas-Sirilertsathit/ku-polls.git
```
2. Change directory to ku-polls
```
cd ku-polls
```
3. Create Virtual Environment
```
python -m venv env
```
4. Activate Virtual Environment
```
env\Scripts\activate # For Window
```
```
source env/bin/activate # For MacOS and Linux
```
5. Install required modules
```
pip install -r requirements.txt
```
6. Apply config

Create a file called ``.env.production`` then copy format of ``sample.env`` and put information into ``.env.production``

7. Run the server
```
python manage.py migrate
```
```
python manage.py loaddata data/polls-v3.json
```
```
python manage.py loaddata data/users.json
```
```
python manage.py runserver
```