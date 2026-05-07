# 🛠️ Python for Development — The Practical Builder's Guide

> **Stop learning syntax. Start shipping software.**
> Web apps, APIs, databases, scrapers, automation, GUIs, ML, devops — all in Python, with real working code.

---

## 📑 Table of Contents

**1. PROJECT SETUP & TOOLING (1–6)**
1. Project Structure (the Right Way)
2. Virtual Environments — venv, poetry, uv
3. Dependency Management & Lockfiles
4. Environment Variables & Secrets (`.env`)
5. Configuration Management (Settings Pattern)
6. CLI App Skeleton with `argparse` / `click` / `typer`

**2. WEB DEVELOPMENT (7–18)**
7. Flask — Minimal Web App
8. Flask — REST API with Blueprints
9. FastAPI — Modern Async APIs
10. FastAPI — Pydantic Validation & Auto-Docs
11. Django — Project & App Setup
12. Django — Models, Views, Templates, URLs
13. Authentication & JWT Tokens
14. File Upload & Static Files
15. Background Tasks (Celery, RQ)
16. WebSockets (FastAPI / Flask-SocketIO)
17. Sending Emails (smtplib, Flask-Mail)
18. Server-Side Templating (Jinja2)

**3. DATABASE & STORAGE (19–26)**
19. SQLite Built-in
20. PostgreSQL with `psycopg`
21. SQLAlchemy ORM — Models & Queries
22. SQLAlchemy — Relationships
23. Alembic Migrations
24. Redis for Caching & Pub/Sub
25. MongoDB with `pymongo`
26. Object Storage with S3 / boto3

**4. API & NETWORKING (27–32)**
27. Calling REST APIs (`requests`, `httpx`)
28. Async HTTP (`aiohttp`, `httpx.AsyncClient`)
29. Pagination, Rate Limiting, Retry Logic
30. GraphQL Client / Server
31. gRPC Basics
32. WebSocket Client

**5. DATA & AUTOMATION (33–40)**
33. Web Scraping (`requests` + `BeautifulSoup`)
34. Browser Automation (Selenium / Playwright)
35. Working with Excel / CSV (pandas, openpyxl)
36. PDF Generation & Parsing (reportlab, pypdf)
37. Image Processing (Pillow)
38. Scheduled Jobs (`schedule`, `APScheduler`, cron)
39. Sending Notifications (Slack, Discord, Telegram)
40. Working with Dates & Times (`datetime`, `arrow`, `pendulum`)

**6. DEVOPS & DEPLOYMENT (41–46)**
41. Docker for Python Apps
42. Docker Compose (Web + DB + Redis)
43. Production WSGI/ASGI (gunicorn, uvicorn)
44. Reverse Proxy with Nginx
45. CI/CD with GitHub Actions
46. Deploying to Cloud (Render, Railway, AWS, Fly.io)

**7. MONITORING & QUALITY (47–52)**
47. Logging in Production
48. Error Tracking (Sentry)
49. Health Checks & Metrics
50. Pre-commit Hooks (Black, Ruff, mypy)
51. Testing Strategy (unit, integration, e2e)
52. API Testing with `pytest` + `httpx`

**8. ADVANCED PRACTICAL TOPICS (53–58)**
53. Building a Python Package
54. Publishing to PyPI
55. Async Database Operations (`asyncpg`, SQLAlchemy 2.0 async)
56. Streaming Data (Server-Sent Events, Kafka)
57. Building a Plugin System
58. Profiling & Performance Optimization

---

## ⚡ The Modern Python Dev Stack (2026)

| Layer | Pick |
|-------|------|
| **Language** | Python 3.12+ |
| **Package manager** | `uv` (fast) or `poetry` |
| **Web framework** | FastAPI (APIs), Django (full apps), Flask (microservices) |
| **ORM** | SQLAlchemy 2.0 + Alembic |
| **Validation** | Pydantic v2 |
| **Tasks** | Celery (heavy) or RQ (light) |
| **Cache** | Redis |
| **Tests** | pytest + httpx |
| **Format/Lint** | Ruff + Black |
| **Type check** | mypy |
| **Container** | Docker + docker-compose |
| **Deploy** | Render / Fly.io / Railway / AWS |

---

# 1️⃣ PROJECT SETUP & TOOLING

---

## 1. Project Structure (the Right Way)

```
myapp/
├── pyproject.toml           # config + deps
├── README.md
├── .env.example             # template; never commit real .env
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── src/
│   └── myapp/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── api/
│       │   ├── __init__.py
│       │   ├── routes.py
│       │   └── schemas.py
│       ├── db/
│       │   ├── __init__.py
│       │   └── models.py
│       └── services/
│           └── user_service.py
├── tests/
│   ├── conftest.py
│   ├── test_api.py
│   └── test_services.py
└── scripts/
    └── seed_db.py
```

**Why `src/` layout?** Forces you to install your package — catches "works in dev but breaks installed" bugs.

---

## 2. Virtual Environments

```bash
# venv — built-in
python3 -m venv .venv
source .venv/bin/activate         # Linux/Mac
.venv\Scripts\activate            # Windows
deactivate

# uv — fastest (recommended for new projects)
pip install uv
uv venv
uv pip install fastapi uvicorn

# poetry — full dependency manager
pip install poetry
poetry init
poetry add fastapi uvicorn
poetry add --group dev pytest black
poetry shell
poetry install
```

---

## 3. Dependency Management

```toml
# pyproject.toml — single source of truth
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "fastapi>=0.110",
    "sqlalchemy>=2.0",
    "pydantic>=2.0",
    "python-dotenv",
]

[project.optional-dependencies]
dev = ["pytest", "black", "ruff", "mypy", "httpx"]

[tool.black]
line-length = 100

[tool.ruff]
line-length = 100
select = ["E", "F", "W", "I", "B", "UP"]
```

**Lockfile:** never commit `requirements.txt` alone in 2026 — use a lockfile that pins exact versions and hashes.

```bash
# uv (fast)
uv pip compile pyproject.toml -o requirements.txt
uv pip sync requirements.txt

# pip-tools
pip-compile pyproject.toml
pip-sync
```

---

## 4. Environment Variables & Secrets

```bash
# .env (NEVER commit)
DATABASE_URL=postgresql://localhost/mydb
SECRET_KEY=super-secret-change-me
DEBUG=true
```

```python
# config.py — load early, fail fast
from dotenv import load_dotenv
import os

load_dotenv()

DATABASE_URL = os.environ["DATABASE_URL"]      # required — KeyError if missing
SECRET_KEY   = os.environ["SECRET_KEY"]
DEBUG        = os.getenv("DEBUG", "false").lower() == "true"
```

> **Rule:** crash on startup if a required secret is missing. Never silently fall back to a default in production.

---

## 5. Configuration Management — Settings Pattern

```python
# config.py — typed, validated, single source
from pydantic_settings import BaseSettings, SettingsConfigDict
from pydantic import Field

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    app_name:     str  = "MyApp"
    debug:        bool = False
    database_url: str
    secret_key:   str  = Field(min_length=16)
    log_level:    str  = "INFO"
    redis_url:    str  = "redis://localhost:6379/0"

settings = Settings()                    # instantiated once

# Anywhere
from myapp.config import settings
print(settings.database_url)
```

---

## 6. CLI App Skeleton

```python
# Three options, increasing power:

# ---------- argparse (stdlib, verbose) ----------
import argparse
p = argparse.ArgumentParser()
p.add_argument("name")
p.add_argument("--count", type=int, default=1)
args = p.parse_args()
for _ in range(args.count): print(f"Hi {args.name}")

# ---------- click (popular, decorator-based) ----------
# pip install click
import click

@click.command()
@click.argument("name")
@click.option("--count", default=1, help="Times to greet.")
def greet(name, count):
    """Say hi."""
    for _ in range(count): click.echo(f"Hi {name}")

if __name__ == "__main__": greet()

# ---------- typer (FastAPI for CLIs — type-hinted) ----------
# pip install typer
import typer

app = typer.Typer()

@app.command()
def greet(name: str, count: int = 1):
    """Say hi."""
    for _ in range(count): typer.echo(f"Hi {name}")

if __name__ == "__main__": app()
```

---

# 2️⃣ WEB DEVELOPMENT

---

## 7. Flask — Minimal Web App

```python
# pip install flask
from flask import Flask, render_template, request, jsonify

app = Flask(__name__)

@app.route("/")
def home():
    return "<h1>Hello, World</h1>"

@app.route("/greet/<name>")
def greet(name):
    return render_template("greet.html", name=name)

@app.route("/api/echo", methods=["POST"])
def echo():
    data = request.get_json()
    return jsonify(received=data), 200

if __name__ == "__main__":
    app.run(debug=True)
```

---

## 8. Flask — REST API with Blueprints

```python
# myapp/api/users.py
from flask import Blueprint, request, jsonify, abort

bp = Blueprint("users", __name__, url_prefix="/api/users")

USERS = {}

@bp.get("/")
def list_users():
    return jsonify(list(USERS.values()))

@bp.get("/<int:uid>")
def get_user(uid):
    if uid not in USERS: abort(404)
    return jsonify(USERS[uid])

@bp.post("/")
def create_user():
    data = request.get_json()
    if "name" not in data: abort(400, "name required")
    uid = len(USERS) + 1
    USERS[uid] = {"id": uid, **data}
    return jsonify(USERS[uid]), 201

@bp.delete("/<int:uid>")
def delete_user(uid):
    USERS.pop(uid, None)
    return "", 204

# myapp/__init__.py
from flask import Flask
from .api.users import bp as users_bp

def create_app():
    app = Flask(__name__)
    app.register_blueprint(users_bp)
    return app
```

---

## 9. FastAPI — Modern Async APIs

```python
# pip install fastapi uvicorn[standard]
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(title="My API", version="1.0")

class User(BaseModel):
    name: str
    age: int

USERS: dict[int, User] = {}

@app.get("/")
async def root():
    return {"msg": "hello"}

@app.get("/users/{uid}")
async def get_user(uid: int):
    if uid not in USERS:
        raise HTTPException(404, "user not found")
    return USERS[uid]

@app.post("/users", status_code=201)
async def create_user(user: User):
    uid = len(USERS) + 1
    USERS[uid] = user
    return {"id": uid, **user.model_dump()}
```

```bash
uvicorn main:app --reload                  # dev
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4   # prod
# Auto Swagger docs:  http://localhost:8000/docs
```

---

## 10. FastAPI — Pydantic Validation

```python
from pydantic import BaseModel, EmailStr, Field, field_validator
from typing import Annotated
from fastapi import FastAPI, Query, Path

class UserCreate(BaseModel):
    name:     str = Field(min_length=2, max_length=50)
    email:    EmailStr
    age:      int = Field(ge=0, le=150)
    password: str = Field(min_length=8)

    @field_validator("name")
    @classmethod
    def no_digits_in_name(cls, v):
        if any(c.isdigit() for c in v):
            raise ValueError("Name cannot contain digits")
        return v

app = FastAPI()

@app.post("/users")
async def create(user: UserCreate):
    return {"created": user.model_dump(exclude={"password"})}

# Path & query validation
@app.get("/items/{item_id}")
async def get_item(
    item_id: Annotated[int, Path(gt=0)],
    q:       Annotated[str | None, Query(max_length=50)] = None,
):
    return {"id": item_id, "q": q}
```

---

## 11. Django — Project & App Setup

```bash
pip install django
django-admin startproject mysite
cd mysite
python manage.py startapp blog
python manage.py runserver
```

```python
# mysite/settings.py — add app
INSTALLED_APPS = [
    ...,
    "blog",
]

# blog/models.py
from django.db import models

class Post(models.Model):
    title       = models.CharField(max_length=200)
    body        = models.TextField()
    created_at  = models.DateTimeField(auto_now_add=True)
    author      = models.ForeignKey("auth.User", on_delete=models.CASCADE)

    def __str__(self): return self.title
```

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

---

## 12. Django — Views, Templates, URLs

```python
# blog/views.py
from django.shortcuts import render, get_object_or_404
from .models import Post

def post_list(request):
    posts = Post.objects.order_by("-created_at")
    return render(request, "blog/list.html", {"posts": posts})

def post_detail(request, pk):
    post = get_object_or_404(Post, pk=pk)
    return render(request, "blog/detail.html", {"post": post})

# blog/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path("",         views.post_list,   name="post-list"),
    path("<int:pk>/", views.post_detail, name="post-detail"),
]

# mysite/urls.py
from django.urls import path, include
urlpatterns = [
    path("admin/", admin.site.urls),
    path("blog/",  include("blog.urls")),
]
```

```html
<!-- blog/templates/blog/list.html -->
{% extends "base.html" %}
{% block content %}
<h1>Posts</h1>
{% for post in posts %}
  <article>
    <h2><a href="{% url 'post-detail' post.pk %}">{{ post.title }}</a></h2>
    <p>{{ post.body|truncatewords:30 }}</p>
  </article>
{% endfor %}
{% endblock %}
```

---

## 13. Authentication & JWT Tokens

```python
# pip install python-jose[cryptography] passlib[bcrypt]
from datetime import datetime, timedelta, timezone
from jose import JWTError, jwt
from passlib.context import CryptContext
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

SECRET_KEY = "..."        # from env!
ALGORITHM  = "HS256"
EXPIRE_MIN = 30

pwd     = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2  = OAuth2PasswordBearer(tokenUrl="/login")

def hash_password(p):    return pwd.hash(p)
def verify_password(p, h): return pwd.verify(p, h)

def create_token(data: dict):
    to_encode = data.copy()
    to_encode["exp"] = datetime.now(timezone.utc) + timedelta(minutes=EXPIRE_MIN)
    return jwt.encode(to_encode, SECRET_KEY, ALGORITHM)

def get_current_user(token: str = Depends(oauth2)):
    cred_exc = HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid token")
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username = payload.get("sub")
        if not username: raise cred_exc
    except JWTError:
        raise cred_exc
    return username

# Use in routes
@app.get("/me")
async def me(user: str = Depends(get_current_user)):
    return {"user": user}
```

---

## 14. File Upload & Static Files

```python
# FastAPI
from fastapi import FastAPI, UploadFile, File
from fastapi.staticfiles import StaticFiles
from pathlib import Path
import shutil

app = FastAPI()
UPLOAD_DIR = Path("uploads"); UPLOAD_DIR.mkdir(exist_ok=True)

app.mount("/static", StaticFiles(directory="static"), name="static")

@app.post("/upload")
async def upload(file: UploadFile = File(...)):
    if file.size > 5 * 1024 * 1024:                  # 5 MB cap
        return {"error": "file too large"}
    target = UPLOAD_DIR / file.filename
    with target.open("wb") as f:
        shutil.copyfileobj(file.file, f)
    return {"saved": file.filename, "size": target.stat().st_size}
```

> **Always validate filename, size, and MIME type** before saving uploads.

---

## 15. Background Tasks

```python
# Lightweight: FastAPI BackgroundTasks
from fastapi import BackgroundTasks

@app.post("/send-email")
async def send_email(email: str, bg: BackgroundTasks):
    bg.add_task(send_email_sync, email)         # runs after response returned
    return {"queued": True}

# Production: Celery + Redis
# pip install celery redis
# tasks.py
from celery import Celery
celery = Celery("myapp", broker="redis://localhost:6379/0",
                          backend="redis://localhost:6379/0")

@celery.task
def send_email_async(email):
    print(f"Sending to {email}")
    # actual send work...

# Trigger from web layer
send_email_async.delay("a@b.com")        # async dispatch

# Run worker:  celery -A tasks worker --loglevel=info
```

---

## 16. WebSockets

```python
# FastAPI
from fastapi import WebSocket, WebSocketDisconnect

clients = set()

@app.websocket("/ws")
async def chat(ws: WebSocket):
    await ws.accept()
    clients.add(ws)
    try:
        while True:
            msg = await ws.receive_text()
            for client in clients:
                if client != ws:
                    await client.send_text(msg)
    except WebSocketDisconnect:
        clients.remove(ws)
```

```javascript
// browser
const ws = new WebSocket("ws://localhost:8000/ws");
ws.onmessage = (e) => console.log("got:", e.data);
ws.send("hello");
```

---

## 17. Sending Emails

```python
# Plain SMTP — for low volume / dev
import smtplib
from email.message import EmailMessage

msg = EmailMessage()
msg["From"]    = "me@example.com"
msg["To"]      = "you@example.com"
msg["Subject"] = "Hi"
msg.set_content("Hello plain text")
msg.add_alternative("<h1>Hello HTML</h1>", subtype="html")

with smtplib.SMTP("smtp.gmail.com", 587) as s:
    s.starttls()
    s.login("me@gmail.com", "app-password")
    s.send_message(msg)

# Production: use a service (SendGrid, Postmark, AWS SES, Resend)
# pip install resend
import resend
resend.api_key = "re_..."
resend.Emails.send({
    "from": "noreply@yourdomain.com",
    "to":   ["user@example.com"],
    "subject": "Welcome",
    "html":    "<p>Welcome to the app!</p>",
})
```

---

## 18. Server-Side Templating with Jinja2

```python
# Used by Flask & FastAPI (with Jinja2Templates)
from jinja2 import Environment, FileSystemLoader

env = Environment(loader=FileSystemLoader("templates"), autoescape=True)
tpl = env.get_template("email.html")
rendered = tpl.render(user="Alice", items=[1, 2, 3])
```

```html
<!-- email.html -->
{% extends "base.html" %}
{% block body %}
  <h1>Hi {{ user }}</h1>
  <ul>
  {% for item in items %}
    <li>{{ item }}</li>
  {% endfor %}
  </ul>
  {% if items|length > 5 %}
    <p>That's a lot!</p>
  {% endif %}
{% endblock %}
```

---

# 3️⃣ DATABASE & STORAGE

---

## 19. SQLite (Built-in)

```python
import sqlite3
from contextlib import contextmanager

@contextmanager
def get_db():
    conn = sqlite3.connect("app.db")
    conn.row_factory = sqlite3.Row              # dict-like rows
    try:
        yield conn
        conn.commit()
    except:
        conn.rollback(); raise
    finally:
        conn.close()

with get_db() as db:
    db.execute("""CREATE TABLE IF NOT EXISTS users(
                    id INTEGER PRIMARY KEY,
                    name TEXT NOT NULL,
                    email TEXT UNIQUE)""")
    db.execute("INSERT INTO users (name, email) VALUES (?, ?)", ("Alice", "a@b.com"))
    for row in db.execute("SELECT * FROM users"):
        print(dict(row))
```

> **Always parameterize** — never f-string SQL. SQLite is great for dev, embedded apps, and apps under ~10K writes/sec.

---

## 20. PostgreSQL with `psycopg`

```python
# pip install "psycopg[binary]"
import psycopg
from psycopg.rows import dict_row

with psycopg.connect("postgresql://user:pass@localhost/mydb",
                     row_factory=dict_row) as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT * FROM users WHERE email = %s", ("a@b.com",))
        for row in cur:
            print(row)

# Connection pooling for web apps
from psycopg_pool import ConnectionPool
pool = ConnectionPool("postgresql://localhost/mydb", min_size=4, max_size=20)

with pool.connection() as conn:
    rows = conn.execute("SELECT * FROM users").fetchall()
```

---

## 21. SQLAlchemy ORM

```python
# pip install sqlalchemy
from sqlalchemy import create_engine, String, Integer, ForeignKey, select
from sqlalchemy.orm import (DeclarativeBase, Mapped, mapped_column,
                            relationship, Session)

class Base(DeclarativeBase): pass

class User(Base):
    __tablename__ = "users"
    id:    Mapped[int] = mapped_column(primary_key=True)
    name:  Mapped[str] = mapped_column(String(50))
    email: Mapped[str] = mapped_column(String(100), unique=True)

engine = create_engine("sqlite:///app.db", echo=True)
Base.metadata.create_all(engine)

# CRUD
with Session(engine) as s:
    # Create
    s.add(User(name="Alice", email="a@b.com"))
    s.commit()

    # Read
    user = s.scalar(select(User).where(User.email == "a@b.com"))
    users = s.scalars(select(User).order_by(User.id)).all()

    # Update
    user.name = "Alicia"
    s.commit()

    # Delete
    s.delete(user)
    s.commit()
```

---

## 22. SQLAlchemy — Relationships

```python
class User(Base):
    __tablename__ = "users"
    id:    Mapped[int] = mapped_column(primary_key=True)
    name:  Mapped[str]
    posts: Mapped[list["Post"]] = relationship(back_populates="author")

class Post(Base):
    __tablename__ = "posts"
    id:        Mapped[int] = mapped_column(primary_key=True)
    title:     Mapped[str]
    user_id:   Mapped[int] = mapped_column(ForeignKey("users.id"))
    author:    Mapped[User] = relationship(back_populates="posts")

# Eager-load to avoid N+1
from sqlalchemy.orm import selectinload
users = s.scalars(select(User).options(selectinload(User.posts))).all()
for u in users:
    print(u.name, len(u.posts))
```

---

## 23. Alembic Migrations

```bash
pip install alembic
alembic init migrations

# Edit alembic.ini & migrations/env.py to point at your engine + Base.metadata
alembic revision --autogenerate -m "add users table"
alembic upgrade head
alembic downgrade -1
```

---

## 24. Redis for Caching & Pub/Sub

```python
# pip install redis
import redis, json

r = redis.from_url("redis://localhost:6379/0", decode_responses=True)

# Strings & TTL
r.set("user:1", json.dumps({"name": "Alice"}), ex=60)
data = json.loads(r.get("user:1"))

# Counters & rate limiting
r.incr("api:hits")
if r.incr(f"rate:{ip}") == 1: r.expire(f"rate:{ip}", 60)
if int(r.get(f"rate:{ip}") or 0) > 100:
    raise Exception("Rate limit")

# Cache decorator
def cached(ttl=60):
    def deco(fn):
        def wrapper(*args, **kwargs):
            key = f"{fn.__name__}:{args}:{kwargs}"
            if (v := r.get(key)) is not None:
                return json.loads(v)
            result = fn(*args, **kwargs)
            r.set(key, json.dumps(result), ex=ttl)
            return result
        return wrapper
    return deco

# Pub/Sub
pub = r
sub = r.pubsub(); sub.subscribe("news")
pub.publish("news", "breaking story")
for m in sub.listen():
    if m["type"] == "message": print(m["data"])
```

---

## 25. MongoDB with `pymongo`

```python
# pip install pymongo
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017")
db     = client.mydb
users  = db.users

# Insert
users.insert_one({"name": "Alice", "tags": ["admin"]})
users.insert_many([{"name": "Bob"}, {"name": "Carol"}])

# Query
for u in users.find({"tags": "admin"}): print(u)
alice = users.find_one({"name": "Alice"})

# Update
users.update_one({"name": "Alice"}, {"$set": {"age": 30}})
users.update_many({}, {"$inc": {"visits": 1}})

# Delete
users.delete_one({"name": "Bob"})

# Aggregation
pipeline = [
    {"$match": {"age": {"$gte": 18}}},
    {"$group": {"_id": "$country", "count": {"$sum": 1}}},
    {"$sort":  {"count": -1}},
]
for r in users.aggregate(pipeline): print(r)
```

---

## 26. Object Storage with S3 / boto3

```python
# pip install boto3
import boto3
from botocore.exceptions import ClientError

s3 = boto3.client("s3", region_name="us-east-1")

# Upload
s3.upload_file("local.txt", "my-bucket", "remote/path/file.txt")

# Download
s3.download_file("my-bucket", "remote/path/file.txt", "local.txt")

# List
for obj in s3.list_objects_v2(Bucket="my-bucket").get("Contents", []):
    print(obj["Key"], obj["Size"])

# Pre-signed URL (temporary download link)
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "my-bucket", "Key": "private.pdf"},
    ExpiresIn=3600,
)

# Delete
s3.delete_object(Bucket="my-bucket", Key="remote/path/file.txt")

# Works with any S3-compatible service: AWS, MinIO, R2, Wasabi, DigitalOcean Spaces.
```

---

# 4️⃣ API & NETWORKING

---

## 27. Calling REST APIs

```python
# requests — sync, ubiquitous
import requests

r = requests.get("https://api.github.com/users/torvalds", timeout=10)
r.raise_for_status()
data = r.json()

# Session — connection pooling, default headers
with requests.Session() as s:
    s.headers["User-Agent"] = "MyApp/1.0"
    s.headers["Authorization"] = f"Bearer {token}"
    s.get("https://api.example.com/me")
    s.post("https://api.example.com/items", json={"name": "x"})

# httpx — modern, sync + async, recommended for new code
import httpx

with httpx.Client(base_url="https://api.example.com",
                  headers={"Authorization": f"Bearer {token}"},
                  timeout=10) as c:
    r = c.get("/me")
    print(r.json())
```

---

## 28. Async HTTP

```python
import asyncio, httpx

async def fetch(client, url):
    r = await client.get(url)
    r.raise_for_status()
    return r.json()

async def main():
    urls = [f"https://api.example.com/items/{i}" for i in range(20)]
    async with httpx.AsyncClient() as client:
        results = await asyncio.gather(*(fetch(client, u) for u in urls))
    return results

asyncio.run(main())

# aiohttp alternative
import aiohttp
async with aiohttp.ClientSession() as session:
    async with session.get(url) as resp:
        data = await resp.json()
```

---

## 29. Pagination, Rate Limiting, Retry Logic

```python
# Pagination — generator approach
def paginated(url, params=None):
    params = params or {}
    while url:
        r = requests.get(url, params=params); r.raise_for_status()
        data = r.json()
        yield from data["items"]
        url = data.get("next")
        params = None       # next URL already has params

for item in paginated("https://api.example.com/items"):
    process(item)

# Retry with exponential backoff (tenacity is lovely)
# pip install tenacity
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

@retry(
    stop=stop_after_attempt(5),
    wait=wait_exponential(multiplier=1, min=2, max=30),
    retry=retry_if_exception_type((requests.ConnectionError, requests.Timeout)),
)
def safe_get(url):
    r = requests.get(url, timeout=10)
    r.raise_for_status()
    return r.json()

# Rate limiting — token bucket using time
import time
class RateLimiter:
    def __init__(self, calls_per_sec):
        self.delay = 1 / calls_per_sec
        self.last = 0
    def wait(self):
        gap = time.monotonic() - self.last
        if gap < self.delay: time.sleep(self.delay - gap)
        self.last = time.monotonic()

rl = RateLimiter(5)        # 5 req/s
for url in urls:
    rl.wait(); fetch(url)
```

---

## 30. GraphQL — Client / Server

```python
# Client (gql) — pip install gql[requests]
from gql import gql, Client
from gql.transport.requests import RequestsHTTPTransport

transport = RequestsHTTPTransport(url="https://api.example.com/graphql",
                                  headers={"Authorization": "Bearer ..."})
client = Client(transport=transport)
query = gql("""
  query GetUser($id: ID!) {
    user(id: $id) { name email }
  }
""")
result = client.execute(query, variable_values={"id": "1"})

# Server with strawberry (FastAPI integration)
# pip install strawberry-graphql[fastapi]
import strawberry
from strawberry.fastapi import GraphQLRouter

@strawberry.type
class User:
    id:   int
    name: str

@strawberry.type
class Query:
    @strawberry.field
    def user(self, id: int) -> User:
        return User(id=id, name="Alice")

schema = strawberry.Schema(Query)
app.include_router(GraphQLRouter(schema), prefix="/graphql")
```

---

## 31. gRPC Basics

```protobuf
// service.proto
syntax = "proto3";
service Greeter {
    rpc Hello(HelloReq) returns (HelloResp);
}
message HelloReq  { string name = 1; }
message HelloResp { string msg  = 1; }
```

```bash
pip install grpcio grpcio-tools
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto
```

```python
# server.py
import grpc, service_pb2, service_pb2_grpc
from concurrent import futures

class Greeter(service_pb2_grpc.GreeterServicer):
    def Hello(self, req, ctx):
        return service_pb2.HelloResp(msg=f"Hi {req.name}")

server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
service_pb2_grpc.add_GreeterServicer_to_server(Greeter(), server)
server.add_insecure_port("[::]:50051")
server.start(); server.wait_for_termination()

# client.py
channel = grpc.insecure_channel("localhost:50051")
stub = service_pb2_grpc.GreeterStub(channel)
print(stub.Hello(service_pb2.HelloReq(name="Alice")).msg)
```

---

## 32. WebSocket Client

```python
# pip install websockets
import asyncio, websockets

async def chat():
    async with websockets.connect("wss://echo.websocket.org") as ws:
        await ws.send("hello")
        async for msg in ws:
            print("got:", msg)
            break

asyncio.run(chat())
```

---

# 5️⃣ DATA & AUTOMATION

---

## 33. Web Scraping

```python
# pip install requests beautifulsoup4 lxml
import requests
from bs4 import BeautifulSoup

r = requests.get("https://news.ycombinator.com",
                 headers={"User-Agent": "Mozilla/5.0"})
soup = BeautifulSoup(r.text, "lxml")

for link in soup.select("span.titleline > a")[:10]:
    print(link.text.strip(), "->", link.get("href"))

# Respect robots.txt; consider rate limiting; use the site's API if available.
```

---

## 34. Browser Automation

```python
# Playwright — modern, recommended (faster than Selenium)
# pip install playwright && playwright install
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto("https://example.com/login")
    page.fill("input[name=username]", "alice")
    page.fill("input[name=password]", "secret")
    page.click("button[type=submit]")
    page.wait_for_url("**/dashboard")
    print(page.title())
    page.screenshot(path="dashboard.png")
    browser.close()

# Selenium alternative
from selenium import webdriver
from selenium.webdriver.common.by import By
driver = webdriver.Chrome()
driver.get("https://example.com")
driver.find_element(By.NAME, "q").send_keys("python")
driver.quit()
```

---

## 35. Excel / CSV with pandas

```python
# pip install pandas openpyxl
import pandas as pd

# Read
df = pd.read_csv("data.csv")
df = pd.read_excel("data.xlsx", sheet_name="Sheet1")

# Filter, transform
df = df[df["age"] >= 18]
df["full_name"] = df["first"] + " " + df["last"]
df["age_group"] = pd.cut(df["age"], bins=[0, 18, 65, 120], labels=["minor", "adult", "senior"])

# Group
summary = df.groupby("country")["sales"].agg(["sum", "mean", "count"])
print(summary)

# Write
df.to_csv("out.csv", index=False)
df.to_excel("out.xlsx", index=False, sheet_name="Results")

# Multi-sheet writing
with pd.ExcelWriter("report.xlsx") as w:
    summary.to_excel(w, sheet_name="Summary")
    df.to_excel(w,      sheet_name="Raw", index=False)
```

---

## 36. PDF Generation & Parsing

```python
# Generate — reportlab (low-level) or weasyprint (HTML→PDF, easier)
# pip install weasyprint
from weasyprint import HTML
HTML(string="<h1>Invoice #123</h1><p>Amount: $100</p>").write_pdf("invoice.pdf")

# Read / parse — pypdf
# pip install pypdf
from pypdf import PdfReader
r = PdfReader("invoice.pdf")
for page in r.pages:
    print(page.extract_text())

# Merge / split
from pypdf import PdfWriter
w = PdfWriter()
for path in ["a.pdf", "b.pdf"]:
    w.append(path)
w.write("merged.pdf")
```

---

## 37. Image Processing with Pillow

```python
# pip install pillow
from PIL import Image, ImageFilter, ImageDraw, ImageFont

img = Image.open("photo.jpg")
print(img.size, img.format)

# Resize, crop, rotate
thumb = img.copy(); thumb.thumbnail((200, 200)); thumb.save("thumb.jpg")
crop  = img.crop((100, 100, 400, 400))
rot   = img.rotate(45, expand=True)

# Filters
blurred = img.filter(ImageFilter.GaussianBlur(radius=4))
gray    = img.convert("L")

# Add watermark
draw = ImageDraw.Draw(img)
draw.text((10, 10), "© MyApp", fill="white")
img.save("watermarked.jpg", quality=85)

# Batch convert
from pathlib import Path
for p in Path(".").glob("*.png"):
    Image.open(p).convert("RGB").save(p.with_suffix(".jpg"))
```

---

## 38. Scheduled Jobs

```python
# In-process — schedule (simple)
# pip install schedule
import schedule, time

def job(): print("running")

schedule.every(10).minutes.do(job)
schedule.every().hour.at(":15").do(job)
schedule.every().day.at("09:00").do(job)
schedule.every().monday.do(job)

while True:
    schedule.run_pending()
    time.sleep(1)

# In-process async — APScheduler
# pip install apscheduler
from apscheduler.schedulers.asyncio import AsyncIOScheduler

sched = AsyncIOScheduler()
sched.add_job(job, "cron", hour=9, minute=0)
sched.add_job(job, "interval", minutes=10)
sched.start()

# Production: cron + a script, or Celery beat, or system scheduler.
```

---

## 39. Sending Notifications

```python
# Slack
import requests
def slack(msg, webhook_url):
    requests.post(webhook_url, json={"text": msg}, timeout=5)

# Discord
def discord(msg, webhook_url):
    requests.post(webhook_url, json={"content": msg}, timeout=5)

# Telegram
def telegram(msg, bot_token, chat_id):
    requests.post(f"https://api.telegram.org/bot{bot_token}/sendMessage",
                  json={"chat_id": chat_id, "text": msg, "parse_mode": "HTML"})

# Trigger from anywhere
slack(":fire: Deploy complete", os.environ["SLACK_WEBHOOK"])
```

---

## 40. Dates & Times

```python
from datetime import datetime, date, timedelta, timezone, UTC

# Always use timezone-aware datetimes in apps
now = datetime.now(UTC)                     # 3.11+
now = datetime.now(timezone.utc)            # older

# Parsing / formatting
d = datetime.strptime("2026-05-07", "%Y-%m-%d")
print(d.strftime("%B %d, %Y"))              # May 07, 2026
print(d.isoformat())

# Arithmetic
yesterday = now - timedelta(days=1)
in_a_week = now + timedelta(weeks=1)
elapsed   = (datetime.now(UTC) - start).total_seconds()

# Better APIs (3rd-party)
# pip install pendulum
import pendulum
now  = pendulum.now("Asia/Kolkata")
then = now.subtract(hours=3)
print(now.diff_for_humans(then))            # "3 hours ago"
print(pendulum.parse("2026-05-07T10:30:00+05:30"))
```

---

# 6️⃣ DEVOPS & DEPLOYMENT

---

## 41. Docker for Python Apps

```dockerfile
# Dockerfile — multi-stage, slim, secure
FROM python:3.12-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
WORKDIR /app

FROM base AS deps
COPY requirements.txt .
RUN pip install --user -r requirements.txt

FROM base
RUN useradd -m -u 1000 appuser
COPY --from=deps /root/.local /home/appuser/.local
COPY --chown=appuser:appuser . .
USER appuser
ENV PATH="/home/appuser/.local/bin:$PATH"
EXPOSE 8000
HEALTHCHECK CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1
CMD ["uvicorn", "myapp.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
docker build -t myapp .
docker run -p 8000:8000 --env-file .env myapp
```

```
# .dockerignore
__pycache__/
*.pyc
.venv/
.env
.git/
tests/
*.md
```

---

## 42. Docker Compose

```yaml
# docker-compose.yml
services:
  web:
    build: .
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgresql://app:app@db:5432/myapp
      REDIS_URL:    redis://redis:6379/0
    depends_on:
      db:    {condition: service_healthy}
      redis: {condition: service_started}

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: myapp
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s

  redis:
    image: redis:7-alpine
    volumes:
      - redisdata:/data

  worker:
    build: .
    command: celery -A myapp.tasks worker --loglevel=info
    environment:
      DATABASE_URL: postgresql://app:app@db:5432/myapp
      REDIS_URL:    redis://redis:6379/0
    depends_on: [db, redis]

volumes:
  pgdata:
  redisdata:
```

```bash
docker compose up -d
docker compose logs -f web
docker compose exec web python -m alembic upgrade head
docker compose down
```

---

## 43. Production WSGI / ASGI

```bash
# WSGI (sync — Flask, Django without ASGI)
pip install gunicorn
gunicorn myapp.wsgi:app -w 4 -k gthread --threads 4 \
    --bind 0.0.0.0:8000 --access-logfile - --error-logfile -

# ASGI (async — FastAPI, Starlette, Django ASGI)
pip install "uvicorn[standard]" gunicorn
gunicorn myapp.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000

# Tuning rule of thumb: workers = (2 × CPU) + 1
```

---

## 44. Reverse Proxy with Nginx

```nginx
# /etc/nginx/sites-available/myapp
upstream app {
    server 127.0.0.1:8000;
}

server {
    listen 80;
    server_name myapp.com;

    client_max_body_size 10M;

    location /static/ {
        alias /var/www/myapp/static/;
        expires 30d;
    }

    location / {
        proxy_pass         http://app;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }

    # WebSocket support
    location /ws {
        proxy_pass         http://app;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "upgrade";
    }
}
```

---

## 45. CI/CD with GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:    {branches: [main]}
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: testdb
        ports: ["5432:5432"]
        options: --health-cmd pg_isready --health-interval 5s
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -e .[dev]
      - run: ruff check .
      - run: black --check .
      - run: mypy src/
      - run: pytest -v --cov
        env:
          DATABASE_URL: postgresql://test:test@localhost/testdb

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build & push Docker image
        run: |
          docker build -t myapp:${{ github.sha }} .
          # docker push ... or trigger your platform's deploy webhook
```

---

## 46. Deploying to Cloud

| Platform | Best For | How |
|----------|----------|-----|
| **Render** | Simple full-stack apps | Push to GitHub → auto-deploy |
| **Railway** | Quick prototypes + DBs | One-click Postgres/Redis |
| **Fly.io** | Edge deployment, global | `flyctl launch` (Dockerfile-based) |
| **AWS Lambda** | Event-driven, serverless | Zappa / Mangum + API Gateway |
| **AWS ECS / EKS** | Containers at scale | Docker + Fargate/K8s |
| **DigitalOcean App Platform** | Simple managed | Git-based deploy |
| **Heroku** | Classic PaaS | `Procfile` + Git push |

```yaml
# fly.toml (Fly.io example)
app = "myapp"
primary_region = "bom"

[build]
dockerfile = "Dockerfile"

[http_service]
internal_port = 8000
force_https = true
auto_stop_machines = true
```

```
# Procfile (Heroku/Render)
web:    gunicorn myapp.main:app -k uvicorn.workers.UvicornWorker
worker: celery -A myapp.tasks worker
release: alembic upgrade head
```

---

# 7️⃣ MONITORING & QUALITY

---

## 47. Logging in Production

```python
# logging_config.py — JSON logs play nicely with cloud aggregators
import logging, sys
from logging.config import dictConfig

def setup_logging(level="INFO"):
    dictConfig({
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {
            "json": {
                "()": "pythonjsonlogger.jsonlogger.JsonFormatter",
                "format": "%(asctime)s %(levelname)s %(name)s %(message)s",
            },
            "plain": {"format": "%(asctime)s [%(levelname)s] %(name)s: %(message)s"},
        },
        "handlers": {
            "stdout": {"class": "logging.StreamHandler", "stream": sys.stdout,
                       "formatter": "json"},
        },
        "root": {"level": level, "handlers": ["stdout"]},
    })

# Use module-level logger
logger = logging.getLogger(__name__)
logger.info("user signed in", extra={"user_id": user.id, "ip": request.client.host})
```

---

## 48. Error Tracking with Sentry

```python
# pip install sentry-sdk[fastapi]
import sentry_sdk
from sentry_sdk.integrations.fastapi import FastApiIntegration

sentry_sdk.init(
    dsn=os.environ["SENTRY_DSN"],
    integrations=[FastApiIntegration()],
    traces_sample_rate=0.1,                     # 10% of requests profiled
    environment=os.getenv("ENV", "production"),
    release=os.getenv("GIT_SHA"),
)

# Manual capture
try:
    risky()
except Exception as e:
    sentry_sdk.capture_exception(e)
    raise

# Add user context
sentry_sdk.set_user({"id": user.id, "email": user.email})
sentry_sdk.set_tag("plan", "premium")
```

---

## 49. Health Checks & Metrics

```python
# Liveness — is the app running?
@app.get("/health/live")
async def live():
    return {"status": "ok"}

# Readiness — can it serve traffic? (DB, cache reachable?)
@app.get("/health/ready")
async def ready():
    checks = {}
    try: db.execute(select(1)); checks["db"] = "ok"
    except Exception as e: checks["db"] = f"fail: {e}"
    try: redis.ping(); checks["redis"] = "ok"
    except Exception as e: checks["redis"] = f"fail: {e}"
    code = 200 if all(v == "ok" for v in checks.values()) else 503
    return JSONResponse(checks, status_code=code)

# Prometheus metrics — pip install prometheus-client
from prometheus_client import Counter, Histogram, generate_latest

requests_total = Counter("http_requests_total", "Total requests", ["method", "path", "status"])
request_latency = Histogram("http_request_duration_seconds", "Request latency", ["path"])

@app.middleware("http")
async def metrics_mw(request, call_next):
    with request_latency.labels(path=request.url.path).time():
        resp = await call_next(request)
    requests_total.labels(request.method, request.url.path, resp.status_code).inc()
    return resp

@app.get("/metrics")
async def metrics():
    return Response(generate_latest(), media_type="text/plain")
```

---

## 50. Pre-commit Hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.5.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.10.0
    hooks:
      - id: mypy
        additional_dependencies: [pydantic, types-requests]
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: detect-private-key
```

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

---

## 51. Testing Strategy

```python
# tests/conftest.py — shared fixtures
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import Session
from myapp.db import Base

@pytest.fixture(scope="session")
def engine():
    eng = create_engine("sqlite:///:memory:")
    Base.metadata.create_all(eng)
    return eng

@pytest.fixture
def db(engine):
    with Session(engine) as s:
        yield s
        s.rollback()

# tests/test_users.py
def test_create_user(db):
    from myapp.services import create_user
    u = create_user(db, name="Alice", email="a@b.com")
    assert u.id is not None
    assert u.email == "a@b.com"

# Pyramid: many unit tests, fewer integration, fewest e2e.
# Aim for fast tests — slow tests don't get run.
```

---

## 52. API Testing with `pytest` + `httpx`

```python
# tests/test_api.py
from fastapi.testclient import TestClient
from myapp.main import app

client = TestClient(app)

def test_root():
    r = client.get("/")
    assert r.status_code == 200
    assert r.json() == {"msg": "hello"}

def test_create_user():
    r = client.post("/users", json={"name": "Alice", "age": 30})
    assert r.status_code == 201
    assert r.json()["name"] == "Alice"

def test_validation_error():
    r = client.post("/users", json={"name": "Alice"})
    assert r.status_code == 422

# Async (httpx)
import pytest, httpx

@pytest.mark.asyncio
async def test_async_endpoint():
    async with httpx.AsyncClient(app=app, base_url="http://test") as c:
        r = await c.get("/")
        assert r.status_code == 200
```

---

# 8️⃣ ADVANCED PRACTICAL TOPICS

---

## 53. Building a Python Package

```
mypackage/
├── pyproject.toml
├── README.md
├── LICENSE
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── core.py
│       └── cli.py
└── tests/
    └── test_core.py
```

```toml
[project]
name = "mypackage"
version = "0.1.0"
description = "Does cool stuff"
readme = "README.md"
license = {text = "MIT"}
authors = [{name = "You", email = "you@example.com"}]
requires-python = ">=3.10"
dependencies = ["click>=8.0"]

[project.scripts]
mypackage = "mypackage.cli:main"      # creates a CLI command

[project.urls]
Homepage = "https://github.com/you/mypackage"
Issues   = "https://github.com/you/mypackage/issues"
```

```bash
pip install build
python -m build               # creates dist/*.whl and *.tar.gz
pip install -e .              # editable install while developing
```

---

## 54. Publishing to PyPI

```bash
# Test on TestPyPI first
pip install twine
twine upload --repository testpypi dist/*
pip install -i https://test.pypi.org/simple/ mypackage

# Real PyPI
twine upload dist/*
# Now: pip install mypackage

# Better: automate via GitHub Actions on tag push (see CI/CD section)
```

---

## 55. Async Database Operations

```python
# pip install "sqlalchemy[asyncio]" asyncpg
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from sqlalchemy import select

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/mydb")
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_user(uid: int):
    async with SessionLocal() as session:
        result = await session.execute(select(User).where(User.id == uid))
        return result.scalar_one_or_none()

# FastAPI dependency
async def get_db():
    async with SessionLocal() as session:
        yield session

@app.get("/users/{uid}")
async def read_user(uid: int, db: AsyncSession = Depends(get_db)):
    user = await db.scalar(select(User).where(User.id == uid))
    if not user: raise HTTPException(404)
    return user
```

---

## 56. Streaming Data — SSE & Kafka

```python
# Server-Sent Events (one-way streaming, simpler than WebSocket)
from fastapi.responses import StreamingResponse
import asyncio, json

async def event_generator():
    for i in range(100):
        await asyncio.sleep(1)
        yield f"data: {json.dumps({'count': i})}\n\n"

@app.get("/stream")
async def stream():
    return StreamingResponse(event_generator(), media_type="text/event-stream")

# Kafka — pip install confluent-kafka
from confluent_kafka import Producer, Consumer

# Producer
p = Producer({"bootstrap.servers": "localhost:9092"})
p.produce("events", key="user-1", value=json.dumps({"action": "signup"}).encode())
p.flush()

# Consumer
c = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "my-group",
    "auto.offset.reset": "earliest",
})
c.subscribe(["events"])
while True:
    msg = c.poll(1.0)
    if msg is None: continue
    if msg.error(): print("error:", msg.error()); continue
    print(json.loads(msg.value()))
```

---

## 57. Building a Plugin System

```python
# Approach 1: entry points (setuptools)
# In your plugin's pyproject.toml:
# [project.entry-points."myapp.plugins"]
# json_export = "my_plugin:JsonExporter"

from importlib.metadata import entry_points

def load_plugins(group="myapp.plugins"):
    plugins = {}
    for ep in entry_points(group=group):
        plugins[ep.name] = ep.load()
    return plugins

# Approach 2: directory-based discovery
import importlib, pkgutil

def discover(package_name="myapp.plugins"):
    pkg = importlib.import_module(package_name)
    plugins = {}
    for _, name, _ in pkgutil.iter_modules(pkg.__path__):
        mod = importlib.import_module(f"{package_name}.{name}")
        if hasattr(mod, "register"):
            plugins[name] = mod.register()
    return plugins

# Approach 3: registry decorator
class PluginRegistry:
    def __init__(self): self._plugins = {}
    def register(self, name):
        def deco(cls):
            self._plugins[name] = cls
            return cls
        return deco
    def get(self, name): return self._plugins[name]

registry = PluginRegistry()

@registry.register("csv")
class CSVExporter: ...
```

---

## 58. Profiling & Performance

```python
# Quick — timeit for snippets
import timeit
print(timeit.timeit("sum(range(1000))", number=10_000))

# Function-level — cProfile
import cProfile, pstats
with cProfile.Profile() as p:
    do_work()
pstats.Stats(p).sort_stats("cumulative").print_stats(20)

# Line-level — line_profiler
# pip install line_profiler
# Decorate fns with @profile, run: kernprof -l -v script.py

# Memory — memray (best modern tool)
# pip install memray
# memray run script.py
# memray flamegraph memray-script.bin

# Common wins
# - Vectorize loops with NumPy / pandas
# - Use sets/dicts for membership
# - Cache results — functools.lru_cache, cached_property
# - Avoid global lookups in hot loops
# - Use generators instead of building lists
# - Run CPU-bound work in multiprocessing.Pool
# - For scaling I/O — switch to asyncio
# - Critical sections — Cython, mypyc, or Rust extension via PyO3
```

---

# 🎯 Bonus — Production Checklists

## ⭐ Pre-Launch Checklist

✅ All secrets in env vars, never in code
✅ `DEBUG = False` in production
✅ HTTPS enforced (HSTS header)
✅ CORS configured correctly (no `*` in prod for credentialed endpoints)
✅ Rate limiting on public endpoints
✅ Input validation on every external input (Pydantic helps)
✅ SQL queries parameterized (no string concatenation)
✅ Passwords hashed with bcrypt/argon2
✅ JWT secret rotated, sensible expiry
✅ Database backups automated
✅ Logging to stdout (12-factor)
✅ Error tracking (Sentry) configured
✅ Health checks expose `/health/live` and `/health/ready`
✅ Container runs as non-root user
✅ Resource limits set (CPU/memory)
✅ Migrations run before/at deploy time
✅ Static assets behind CDN
✅ Session cookies: `Secure`, `HttpOnly`, `SameSite=Lax`
✅ Dependencies pinned in lockfile
✅ Vulnerability scan passed (`pip-audit`, `safety`)

---

## ⭐ Library Cheat Sheet — One-Liners

```bash
# Web
fastapi uvicorn[standard]      # async APIs
flask                          # micro web framework
django                         # full-stack framework
starlette                      # ASGI toolkit (FastAPI is built on this)

# Data
pydantic pydantic-settings     # validation + config
sqlalchemy alembic             # ORM + migrations
asyncpg psycopg[binary]        # PostgreSQL drivers
redis                          # cache + queue
pymongo motor                  # MongoDB sync + async

# HTTP
requests httpx aiohttp         # HTTP clients
tenacity                       # retries & backoff

# Tasks
celery rq                      # background workers
apscheduler schedule           # scheduling

# Files
pandas openpyxl                # Excel / CSV
pypdf weasyprint               # PDF read / write
pillow                         # images
python-magic                   # file type detection

# Auth
passlib[bcrypt]                # password hashing
python-jose[cryptography]      # JWT
authlib                        # OAuth flows

# Tooling
black ruff mypy pytest         # quality
pre-commit                     # git hooks
typer click                    # CLI builders

# Cloud
boto3                          # AWS
google-cloud-storage           # GCS
azure-storage-blob             # Azure
sentry-sdk                     # error tracking
```

---

## ⭐ When to Pick Which Web Framework

| Need | Pick |
|------|------|
| New JSON/REST API, want speed + auto-docs | **FastAPI** |
| Full app with admin, auth, ORM bundled | **Django** |
| Tiny service, lots of control | **Flask** |
| ASGI low-level building blocks | **Starlette** |
| Real-time chat / dashboards | **FastAPI** + WebSockets, or **Channels** (Django) |
| Heavy DB-driven CMS | **Django** + Wagtail |
| ML model serving | **FastAPI** (or Litestar / BentoML / TorchServe) |

---

## ⭐ Common Bugs in Production

✅ **Timezone mismatches** — store UTC, convert at edges only.
✅ **N+1 queries** — log SQL in dev; use `selectinload` / `joinedload`.
✅ **Missing indexes** — on FK columns and frequently filtered columns.
✅ **Leaking DB connections** — always use `with` / dependency injection.
✅ **Silent exceptions** — never `except: pass`; log + re-raise or handle specifically.
✅ **Unbounded queues / lists** — set max sizes; backpressure.
✅ **Long requests blocking the event loop** in async — offload to thread pool.
✅ **Thundering herd on cache miss** — use locks (e.g., Redis `SETNX`).
✅ **No request timeouts** — every external call needs a `timeout=`.
✅ **Logging secrets** — sanitize tokens, passwords, PII.

---

## ⭐ Top 10 Habits of Productive Python Devs

1. **Type hints everywhere** — catches bugs early, makes IDE smarter.
2. **Tests first** for any non-trivial code — saves time, not costs it.
3. **Small commits with clear messages** — easier debugging.
4. **Read library source** — your code becomes idiomatic.
5. **Keep dependencies thin** — every dep is future maintenance.
6. **Use linters & formatters** — automate style debates.
7. **Profile before optimizing** — measure, then change.
8. **Logs over prints** — structured, leveled, searchable.
9. **Document the *why*, not the *what*** — code shows what.
10. **Build, ship, learn, repeat.**

---

## ⭐ Project Ideas to Build (Realistic)

| Project | Stack to Try |
|---------|--------------|
| **URL Shortener** | FastAPI + Redis + SQLite |
| **Personal Finance Tracker** | FastAPI + Postgres + Vue/React frontend |
| **Markdown Blog Engine** | Django + Postgres |
| **Discord Bot** | discord.py + SQLite |
| **API Rate Limiter Service** | FastAPI + Redis |
| **Image Upload + Resize Service** | FastAPI + S3 + Pillow |
| **Slack Workflow Automator** | Flask + Slack SDK + Celery |
| **Real-time Chat App** | FastAPI + WebSockets + Redis |
| **CSV → Charts Dashboard** | Streamlit / Dash + pandas |
| **CLI for managing your stuff** | Typer + SQLite |
| **GitHub Webhook Processor** | FastAPI + Celery |
| **Mini SaaS** (auth + billing + dashboard) | Django + Stripe + Postgres |

---

# 💪 GO BUILD SOMETHING REAL!

> **Every senior developer I know says the same thing:**
> Reading docs makes you knowledgeable. Building projects makes you a developer.
>
> 1. Pick **one project** from the list above.
> 2. Set up the stack from §1 (project structure, venv, pyproject.toml).
> 3. Build a tiny v0.1 — even an embarrassingly small one.
> 4. Deploy it (§6) — even to a free tier.
> 5. Iterate. Add tests. Add monitoring. Add features.
>
> The skill is in the doing. **Now go ship.** 🚀
