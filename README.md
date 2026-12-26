# YaMDb with Docker Compose

YaMDb is a team project from the Yandex Practicum course. It stores information about books, films and music, along with reviews and ratings. It does not host the works themselves.

Each title can have one category and multiple genres. Administrators manage both lists. Signed-in users can write one review per title, score it from 1 to 10 and comment on reviews. The title rating is the average of its review scores.

## How the services connect

[Docker Compose](infra/docker-compose.yaml) builds the web service from the [Dockerfile](api_yamdb/Dockerfile). [Nginx](infra/nginx/default.conf) listens on port 80, serves static files and media from shared volumes and forwards API requests to Gunicorn at `web:8000`. Django connects to PostgreSQL at `db:5432`. A named volume stores the database.

This version uses Python 3.7, Django 3.2, Django REST Framework 3.12.4, Simple JWT, PostgreSQL 13 and Nginx 1.21.3. Use an isolated development machine. The dependencies are old, Django accepts any host and Compose publishes port 80 on all interfaces.

## Run locally

Install Docker with Compose and make sure port 80 is free.

~~~bash
git clone https://github.com/TiEnddd/yamdb-docker.git
cd yamdb-docker/infra
~~~

Create a private `.env` file in `infra/`. Replace both placeholders with different, randomly generated values before starting the services. Keep this file out of Git and outside the web build context.

~~~dotenv
DB_NAME=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=REPLACE_WITH_RANDOM_PASSWORD
DB_HOST=db
DB_PORT=5432
SECRET_KEY=REPLACE_WITH_RANDOM_DJANGO_KEY
~~~

~~~bash
docker compose up -d db
docker compose exec db pg_isready -U postgres
~~~

Once PostgreSQL reports that it is accepting connections, start the application.

~~~bash
docker compose up -d --build web nginx
docker compose exec web python manage.py migrate --run-syncdb
docker compose exec web python manage.py collectstatic --noinput
curl -i http://127.0.0.1/api/v1/titles/
~~~

Open [ReDoc](http://127.0.0.1/redoc/) for request methods, permissions, pagination, search and filters. For a 502 response, check `docker compose ps` and inspect `docker compose logs --tail=50 web nginx` locally. Use `docker compose stop` to stop the services.

### Optional sample data

The [CSV importer](api_yamdb/reviews/management/commands/load_data_from_csv.py) reads files from `/app/static/data/`. Check that the files listed in [settings](api_yamdb/api_yamdb/settings.py) are present in the mounted volume. Use a fresh database and local test data only.

~~~bash
docker compose exec web python manage.py load_data_from_csv
~~~

### Run Django without Docker

This checkout also requires PostgreSQL for a virtual environment. From the repository root, use Python 3.7 and export the variables above in your shell. Set `DB_HOST` to the reachable database host and use an existing database and user. Django's development server defaults to [port 8000](http://127.0.0.1:8000/redoc/).

~~~bash
python3.7 -m venv env
source env/bin/activate
python -m pip install --upgrade pip
cd api_yamdb
python -m pip install -r requirements.txt
python manage.py migrate --run-syncdb
python manage.py runserver
~~~

## API examples

Administrators can create accounts and assign roles. Users can also sign up, exchange an email confirmation code for a JWT and edit their profile. The configured email backend writes messages to `sent_emails/` inside the application directory. Use `Authorization: Bearer <access_token>` for protected requests.

| Method | [Path](api_yamdb/api/v1/urls.py) | Action |
| --- | --- | --- |
| POST | `/api/v1/auth/signup/` | Request a confirmation code |
| POST | `/api/v1/auth/token/` | Obtain a token |
| GET | `/api/v1/users/me/` | Read your profile |
| POST | `/api/v1/categories/` | Add a category |
| DELETE | `/api/v1/genres/{slug}/` | Delete a genre |
| PATCH | `/api/v1/titles/{title_id}/` | Update title details |
| GET | `/api/v1/titles/{title_id}/reviews/` | List reviews |
| POST | `/api/v1/titles/{title_id}/reviews/{review_id}/comments/` | Comment on a review |

## Team and related repositories

- [Evgeny Grivtsov](https://github.com/EugeniGrivtsov) developed registration, authentication, permissions, token handling and email confirmation.
- [Vladislav Pak](https://github.com/PakVla) implemented the models, views and endpoints for titles, categories and genres, plus CSV imports.
- [Tikhon Kharitonov](https://github.com/TiEnddd) implemented the models, views and endpoints for reviews and comments, plus title rating calculations.

Related versions of the same course project include the [original API](https://github.com/EugeniGrivtsov/api_yamdb), [Docker Compose setup](https://github.com/EugeniGrivtsov/api_yamdb_docker) and [GitHub Actions deployment to Ubuntu](https://github.com/EugeniGrivtsov/api_yamdb_CI).
