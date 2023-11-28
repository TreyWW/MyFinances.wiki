1. Fork our repo, follow [our guide](https://github.com/TreyWW/MyFinances/wiki/Fork-the-main-repo) to do that

2. Setup your environment variables

```bash
cp .env.sample .env
```

3. Install dependencies (it is suggested to use a virtual environment (VENV) for this)
```bash
pip install -r requirements.txt 
```

4. Run the server with

```bash
python manage.py runserver
```

***

You can run tests with

```bash
python manage.py test
```