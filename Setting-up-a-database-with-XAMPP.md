1. Install [xampp (click here)](https://www.apachefriends.org/)
<details>
<summary>View image of dashboard</summary>
<img src="https://github.com/TreyWW/MyFinances/blob/main/documentation/assets/setup/xampp.png"/>
</details>

2. Add these environment variables

```dotenv
DATABASE_HOST=127.0.0.1 # leave as 127.0.0.1
DATABASE_NAME=myfinances_development # or the name you gave the database (you will have to create this in localhost/phpmyadmin)
DATABASE_USER=root # leave as root
DATABASE_PASS=# leave blank
```