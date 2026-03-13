# FastAPI Layihə Sənədləşməsi

Bu sənədləşmə Talib layihəsinin bütün backend arxitekturasını, qurulum addımlarını və inkişaf prosesində öyrənilən ən yaxşı təcrübələri əhatə edir.

---

## Mündəricat

1. [Layihə Strukturu](#layihə-strukturu)
2. [Qurulum](#qurulum)
3. [Docker və Docker Compose](#docker-və-docker-compose)
4. [Verilənlər Bazası və Alembic](#verilənlər-bazası-və-alembic)
5. [Core Qatı](#core-qatı)
6. [Arxitektura: CRUD / Service / Router](#arxitektura-crud--service--router)
7. [Exception Handling](#exception-handling)
8. [Səhifələmə və Filtrasiya](#səhifələmə-və-filtrasiya)
9. [Users Modulu](#users-modulu)
10. [Auth Modulu](#auth-modulu)
11. [JWT Token Sistemi](#jwt-token-sistemi)
12. [İcazə Sistemi](#i̇cazə-sistemi)
13. [Celery ilə Arxa Plan Tapşırıqları](#celery-ilə-arxa-plan-tapşırıqları)

---

## Layihə Strukturu

```
backend/
├── .env
├── alembic.ini
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── alembic/
│   ├── env.py
│   └── versions/
├── src/
│   ├── main.py
│   ├── auth/
│   │   ├── dependencies.py
│   │   ├── exceptions.py
│   │   ├── router.py
│   │   ├── schemas.py
│   │   └── service.py
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── exception.py
│   │   ├── schema.py
│   │   ├── security.py
│   │   └── worker.py
│   └── users/
│       ├── crud.py
│       ├── exceptions.py
│       ├── models.py
│       ├── router.py
│       ├── schemas.py
│       └── service.py
```

### Qat Məsuliyyətləri

| Qat | Fayl | Vəzifə |
|-----|------|--------|
| Router | `router.py` | HTTP endpoint-lər, sorğu/cavab |
| Service | `service.py` | İş məntiqi, domain qaydaları |
| CRUD | `crud.py` | Verilənlər bazası əməliyyatları (select, insert, update, delete) |
| Schema | `schemas.py` | Pydantic modelləri, validasiya |
| Model | `models.py` | SQLAlchemy ORM modelləri |
| Exception | `exceptions.py` | Domain exception sinifləri |

---

## Qurulum

### Tələblər

- Python 3.12+
- Docker & Docker Compose
- PostgreSQL

### .env Faylı

```env
POSTGRES_USER=talib
POSTGRES_PASSWORD=talib123
POSTGRES_DB=talib
SECRET_KEY=your_secret_key_here
```

`SECRET_KEY` yaratmaq üçün:

```bash
openssl rand -hex 32
```

### Asılılıqlar (requirements.txt)

Əsas paketlər:

| Paket | Məqsəd |
|-------|--------|
| `fastapi` | Web framework |
| `uvicorn` | ASGI server |
| `sqlalchemy` | ORM |
| `asyncpg` | Asinxron PostgreSQL sürücüsü |
| `alembic` | Verilənlər bazası miqrasiyası |
| `pydantic-settings` | Konfiqurasiya idarəetməsi |
| `pwdlib[argon2]` | Şifrə hashleme (Argon2 alqoritmi) |
| `PyJWT` | JWT token yaratma/doğrulama |
| `celery[redis]` | Arxa plan tapşırıq növbəsi |
| `redis` | Celery broker |

---

## Docker və Docker Compose

### Dockerfile

```dockerfile
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

### docker-compose.yml

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:13
    ports:
      - "54032:5432"
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:latest
    ports:
      - "6379:6379"

  worker:
    build: .
    command: celery -A src.core.worker worker --loglevel=info
    volumes:
      - .:/app
    depends_on:
      - redis

volumes:
  postgres_data:
```

### Əmrlər

```bash
# Servisləri başlat
docker compose up

# Yenidən quraraq başlat
docker compose up --build

# Arxa planda başlat
docker compose up -d

# Durdur
docker compose down
```

---

## Verilənlər Bazası və Alembic

### database.py

```python
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker
from sqlalchemy.orm import DeclarativeBase
from src.core.config import settings

engine = create_async_engine(settings.DATABASE_URL, echo=settings.DEBUG)

AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False
)

class Base(DeclarativeBase):
    pass

async def get_db():
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception as e:
            await session.rollback()
            raise e
```

**Vacib məqamlar:**
- `async_sessionmaker` ilə hər sorğu üçün session yaradılır
- `expire_on_commit=False`: commit sonrası obyektə müraciət üçün lazımdır
- `get_db` dependency: sorğu başında açılır, sonunda commit/rollback edilir
- Tranzaksiya idarəetməsi sorğu əhatəsində həyata keçirilir

### Alembic Qurulumu

```bash
# Alembic başlat (ilk qurulum)
alembic init alembic

# Yeni miqrasiya yarat
alembic revision --autogenerate -m "create_users_table"

# Miqrasiyanı tətbiq et
alembic upgrade head

# Son miqrasiyanı geri al
alembic downgrade -1
```

### alembic/env.py — asinxron qurulum

```python
from src.core.config import settings
from src.core.database import Base
from src.users.models import User  # bütün modellər import edilməlidir

config.set_main_option("sqlalchemy.url", settings.DATABASE_URL)
target_metadata = Base.metadata
```

> **Diqqət:** Yeni model əlavə edildikdə `env.py`-ə import edilməlidir, əks halda `autogenerate` işləməz.

---

## Core Qatı

### config.py

`pydantic-settings` ilə tip-təhlükəsiz konfiqurasiya idarəetməsi:

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    APP_NAME: str = "Talib"
    APP_VERSION: str = "0.1.0"
    DEBUG: bool = True

    POSTGRES_USER: str
    POSTGRES_PASSWORD: str
    POSTGRES_DB: str
    POSTGRES_HOST: str = "db"
    POSTGRES_PORT: int = 5432

    @property
    def DATABASE_URL(self) -> str:
        return f"postgresql+asyncpg://{self.POSTGRES_USER}:{self.POSTGRES_PASSWORD}@{self.POSTGRES_HOST}:{self.POSTGRES_PORT}/{self.POSTGRES_DB}"

    SECRET_KEY: str
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7

    CELERY_BROKER_URL: str = "redis://redis:6379/0"
    CELERY_RESULT_BACKEND: str = "redis://redis:6379/0"

    class Config:
        env_file = ".env"
        case_sensitive = True

settings = Settings()
```

### exception.py — Baza Exception

```python
class AppBaseException(Exception):
    def __init__(self, message: str, status_code: int = 400):
        self.message = message
        self.status_code = status_code
        super().__init__(message)
```

### schema.py — Core Səhifələmə

```python
from pydantic import BaseModel, Field

class CorePaginatedFilterModel(BaseModel):
    limit: int = Field(default=10, ge=1)
    offset: int = Field(default=0, ge=0)

    def apply_filters(self, query, model):
        filter_fields = self.model_dump(exclude={"limit", "offset"}, exclude_none=True)
        for field, value in filter_fields.items():
            query = query.where(getattr(model, field) == value)
        return query
```

**Necə işləyir:**
- `model_dump(exclude={"limit", "offset"}, exclude_none=True)` ilə yalnız filtr sahələri götürülür
- `getattr(model, field)` ilə string sahə adı SQLAlchemy sütununa çevrilir
- Yeni filtr əlavə etmək üçün yalnız alt sinfə sahə əlavə etmək kifayətdir

### security.py

```python
from pwdlib import PasswordHash
from datetime import datetime, timedelta, UTC
import jwt
from src.core.config import settings

password_hash = PasswordHash.recommended()  # Argon2 istifadə edir

def hash_password(password: str) -> str:
    return password_hash.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return password_hash.verify(plain_password, hashed_password)

def create_access_token(data: dict) -> str:
    payload = data.copy()
    expire = datetime.now(UTC) + timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    payload.update({"exp": expire, "type": "access"})
    return jwt.encode(payload, settings.SECRET_KEY, algorithm=settings.ALGORITHM)

def create_refresh_token(data: dict) -> str:
    payload = data.copy()
    expire = datetime.now(UTC) + timedelta(days=settings.REFRESH_TOKEN_EXPIRE_DAYS)
    payload.update({"exp": expire, "type": "refresh"})
    return jwt.encode(payload, settings.SECRET_KEY, algorithm=settings.ALGORITHM)

def decode_token(token: str) -> dict:
    return jwt.decode(token, settings.SECRET_KEY, algorithms=[settings.ALGORITHM])
```

**Niyə Argon2?**
- 2015 Şifrə Hashleme Müsabiqəsinin qalibi
- Yaddaş-intensiv → kobud güc hücumlarına daha davamlı
- `bcrypt`-ə nisbətən daha müasir və güvənli

**JWT Payload:**
- `sub`: istifadəçi ID-si (kimin üçündür)
- `exp`: tokenin bitmə vaxtı
- `type`: `"access"` və ya `"refresh"` — token növünü ayırd etmək üçün

---

## Arxitektura: CRUD / Service / Router

### Qat Axını

```
Müştəri Sorğusu
    ↓
Router (HTTP qatı)
    ↓
Service (İş məntiqi)
    ↓
CRUD (Verilənlər bazası müraciəti)
    ↓
PostgreSQL
```

### Məsuliyyət Ayrımı

**CRUD qatı** yalnız bunu bilir:
> "Verilənlər bazasına necə müraciət edim?"

**Service qatı** yalnız bunu bilir:
> "İş qaydaları nədir? Bu vəziyyətdə nə etməliyəm?"

**Router qatı** yalnız bunu bilir:
> "Hansı HTTP metodunu hansı servisə yönləndirəyim?"

### Qərar Sualı

Hansı qata kod yazacağını bilmirsənsə özündən soruş:

> "Bu sual 'verilənlər bazasında nə baş verdi?' sualının cavabıdır, yoxsa 'tətbiq baxımından bunun mənası nədir?' sualının?"

- Verilənlər bazası əməliyyatı → CRUD
- İş qərarı → Service

---

## Exception Handling

### Arxitektura

```
DB Exception (IntegrityError)
    ↓
Domain Exception (EmailDublicateException)
    ↓
Qlobal Handler
    ↓
JSON Cavabı (müştəri)
```

### Niyə belə?

- SQL sorğuları, cədvəl adları, parametrlər müştəriyə sızmır
- Hər qat öz məsuliyyətini daşıyır
- HTTP semantikası düzgün istifadə olunur (409 Conflict, 404 Not Found, 401 Unauthorized və s.)

### Qlobal Exception Handler (main.py)

```python
import logging

logger = logging.getLogger(__name__)

@app.exception_handler(AppBaseException)
async def global_exception_handler(request: Request, exc: AppBaseException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.message}
    )

@app.exception_handler(Exception)
async def unexpected_exception_handler(request: Request, exc: Exception):
    logger.error("Unexpected error: %s", exc, exc_info=True)
    return JSONResponse(
        status_code=500,
        content={"detail": "Something went wrong"}
    )
```

> **Diqqət:** `debug=True` olduqda `Exception` handler işləmir. Production-da `debug=False` edilməlidir.

### HTTP Status Kodları

| Vəziyyət | Status Kodu |
|----------|-------------|
| Uğurlu yaratma | 201 Created |
| Tapılmadı | 404 Not Found |
| Dublikat qeyd | 409 Conflict |
| Yanlış giriş məlumatları | 401 Unauthorized |
| İcazə yoxdur | 403 Forbidden |
| Validasiya xətası | 422 Unprocessable Entity |
| Server xətası | 500 Internal Server Error |

---

## Səhifələmə və Filtrasiya

### İstifadə

```
GET /users?limit=10&offset=0&is_active=true
```

### Formula

```
offset = neçə qeyd atlanacaq
limit  = neçə qeyd qaytarılacaq

Səhifə 1: offset=0,  limit=10
Səhifə 2: offset=10, limit=10
Səhifə 3: offset=20, limit=10
```

### UserFilter

```python
class UserFilter(CorePaginatedFilterModel):
    is_active: bool | None = None
```

`CorePaginatedFilterModel`-dən miras alır, `is_active` filtr sahəsi əlavə edir. Yeni filtr əlavə etmək üçün yalnız sxemaya sahə əlavə etmək kifayətdir.

### CRUD-da İstifadə

```python
async def get_users(self, filters: UserFilter) -> list[User]:
    query = filters.apply_filters(select(User), User)
    result = await self.db.execute(
        query.offset(filters.offset).limit(filters.limit)
    )
    return result.scalars().all()
```

---

## Users Modulu

### Model (models.py)

```python
class User(Base):
    __tablename__ = "users"

    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    email: Mapped[str] = mapped_column(unique=True)
    first_name: Mapped[str] = mapped_column()
    last_name: Mapped[str] = mapped_column()
    password: Mapped[str] = mapped_column()
    is_active: Mapped[bool] = mapped_column(default=True)
    is_superuser: Mapped[bool] = mapped_column(default=False)
    streak_count: Mapped[int] = mapped_column(default=0)
    total_xp: Mapped[int] = mapped_column(default=0)
    created_at: Mapped[DateTime] = mapped_column(DateTime(timezone=True), default=lambda: datetime.now(UTC))
    updated_at: Mapped[DateTime] = mapped_column(DateTime(timezone=True), default=lambda: datetime.now(UTC), onupdate=lambda: datetime.now(UTC))
```

### CRUD (crud.py)

Yalnız verilənlər bazası müraciətlərini ehtiva edir:

```python
class UserCrud:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_user_by_id(self, user_id: UUID) -> User | None: ...
    async def get_user_by_email(self, email: str) -> User | None: ...
    async def get_users(self, filters: UserFilter) -> list[User]: ...
    async def create_user(self, user_data: UserCreate) -> User: ...
    async def update_user(self, user_id: UUID, user_data: UserUpdate) -> User | None: ...
    async def delete_user(self, user_id: UUID) -> bool: ...
```

### Service (service.py)

İş məntiqi burada yerləşir:

```python
class UserService:
    def __init__(self, db: AsyncSession, filters: UserFilter | None = None):
        self.filters = filters
        self.db = db
        self.crud = UserCrud(db=self.db)

    async def create_user(self, user_data: UserCreate) -> User:
        # Əvvəlcə e-poçt yoxlanılır
        existing_user = await self.crud.get_user_by_email(email=user_data.email)
        if existing_user:
            raise EmailDublicateException()
        return await self.crud.create_user(user_data=user_data)
```

### Exceptions (exceptions.py)

```python
class UserNotFoundException(AppBaseException):
    def __init__(self):
        super().__init__(message="User not found", status_code=404)

class EmailDublicateException(AppBaseException):
    def __init__(self):
        super().__init__(message="This email already in use", status_code=409)
```

### Router (router.py)

```python
router = APIRouter(prefix="/users", tags=["users"])

@router.get("/", response_model=list[UserResponse])   # yalnız superuser
@router.get("/me", response_model=UserResponse)        # daxil olan hər kəs
@router.get("/{user_id}", response_model=UserResponse) # yalnız superuser
@router.post("/", response_model=UserResponse)         # hamıya açıq (qeydiyyat)
@router.put("/{user_id}", response_model=UserResponse) # superuser və ya özü
@router.delete("/{user_id}")                           # yalnız superuser
```

> **Vacib:** `/me` endpoint-i `/{user_id}`-dən **əvvəl** təyin edilməlidir. Əks halda FastAPI `me` sətirini UUID kimi parse etməyə çalışır və xəta verir.

---

## Auth Modulu

### Sxemlər (schemas.py)

```python
class LoginRequest(BaseModel):
    email: EmailStr
    password: str

class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str

class RefreshRequest(BaseModel):
    refresh_token: str
```

### Service (service.py)

```python
class AuthService:
    def __init__(self, db: AsyncSession):
        self.db = db
        self.crud = UserCrud(db=self.db)

    async def login(self, login_data: LoginRequest) -> TokenResponse:
        user = await self.crud.get_user_by_email(email=login_data.email)
        if not user:
            raise InvalidCredentialsException()
        if not verify_password(login_data.password, user.password):
            raise InvalidCredentialsException()

        access_token = create_access_token({"sub": str(user.id)})
        refresh_token = create_refresh_token({"sub": str(user.id)})
        send_login_message.delay(user.email)  # Celery tapşırığı
        return TokenResponse(access_token=access_token, refresh_token=refresh_token)

    async def refresh_token(self, refresh_data: RefreshRequest) -> TokenResponse:
        try:
            payload = decode_token(refresh_data.refresh_token)
        except Exception:
            raise InvalidCredentialsException()
        if payload.get("type") != "refresh":
            raise InvalidCredentialsException()
        access_token = create_access_token({"sub": payload["sub"]})
        return TokenResponse(access_token=access_token, refresh_token=refresh_data.refresh_token)
```

> **Təhlükəsizlik qeydi:** Giriş xətalarında "e-poçt yanlışdır" və ya "şifrə yanlışdır" ayrımı edilmir. Hər ikisi üçün eyni `InvalidCredentialsException` atılır. Bu, istifadəçi sadalama hücumunu önləyir.

### Endpoint-lər (router.py)

```
POST /api/v1/auth/login    → access_token + refresh_token qaytarır
POST /api/v1/auth/refresh  → yeni access_token qaytarır
```

### Exceptions (exceptions.py)

```python
class InvalidCredentialsException(AppBaseException):
    def __init__(self):
        super().__init__(message="Invalid email or password", status_code=401)

class ForbiddenException(AppBaseException):
    def __init__(self):
        super().__init__(message="You don't have permission to perform this action", status_code=403)
```

---

## JWT Token Sistemi

### Token Növləri

| | Access Token | Refresh Token |
|--|--|--|
| Ömrü | 30 dəqiqə | 7 gün |
| İstifadəsi | hər sorğuda header-da | yalnız yeni token almaq üçün |
| Bitdikdə | refresh token ilə yenilə | yenidən giriş edin |

### Token Payload

```json
{
  "sub": "user-uuid-here",
  "exp": 1234567890,
  "type": "access"
}
```

- `sub`: istifadəçi ID-si
- `exp`: Unix timestamp olaraq son istifadə tarixi
- `type`: token növü (access/refresh ayrımı üçün)

> **Təhlükəsizlik qeydi:** JWT imzalanır, lakin şifrələnmir. Payload base64 ilə kodlanmışdır, hər kəs decode edə bilər. Həssas məlumat (şifrə, kredit kartı və s.) payload-a qoyulmamalıdır.

### get_current_user Dependency (dependencies.py)

```python
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

http_bearer = HTTPBearer()

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(http_bearer),
    db: AsyncSession = Depends(get_db)
) -> User:
    token = credentials.credentials
    try:
        payload = decode_token(token=token)
    except jwt.ExpiredSignatureError:
        raise InvalidCredentialsException()
    except jwt.InvalidTokenError:
        raise InvalidCredentialsException()

    if payload.get("type") != "access":
        raise InvalidCredentialsException()

    user_id = payload.get("sub")
    user = await UserCrud(db=db).get_user_by_id(user_id=user_id)
    if not user:
        raise InvalidCredentialsException()

    return user
```

### Swagger-da Test Etmək

1. `POST /api/v1/auth/login` ilə token al
2. Yuxarı sağdakı **Authorize** düyməsinə bas
3. `access_token` dəyərini yapışdır
4. Artıq bütün qorunan endpoint-lər işləyir

---

## İcazə Sistemi

### Dependency Əsaslı Yanaşma

Bu layihə üçün ən uyğun üsul. Hər endpoint-ə xüsusi dependency əlavə edilir.

```python
# Daxil olan hər kəs
current_user: User = Depends(get_current_user)

# Yalnız superuser
current_user: User = Depends(get_current_superuser)
```

### get_current_superuser

```python
async def get_current_superuser(
    current_user: User = Depends(get_current_user)
) -> User:
    if not current_user.is_superuser:
        raise ForbiddenException()
    return current_user
```

### Endpoint Əsaslı Qaydalar

| Endpoint | Qayda |
|----------|-------|
| `GET /users` | Yalnız superuser |
| `GET /users/me` | Daxil olan hər kəs |
| `GET /users/{id}` | Yalnız superuser |
| `POST /users` | Hamıya açıq (qeydiyyat) |
| `PUT /users/{id}` | Superuser və ya öz qeydi |
| `DELETE /users/{id}` | Yalnız superuser |

### Öz Qeydini Yeniləmək

```python
@router.put("/{user_id}", response_model=UserResponse)
async def update_user(
    user_id: UUID,
    user_data: UserUpdate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    if not current_user.is_superuser and current_user.id != user_id:
        raise ForbiddenException()
    ...
```

---

## Celery ilə Arxa Plan Tapşırıqları

### Niyə Celery?

FastAPI-nin öz `BackgroundTasks`-ı sadə işlər üçün uyğundur. Uzun sürən işlər (e-poçt göndərmə, hesabat yaratma və s.) üçün Celery istifadə edilir. Celery tapşırıqları ayrı prosesdə işləyir.

### Arxitektura

```
FastAPI (tapşırığı növbəyə əlavə edir)
    ↓
Redis (mesaj növbəsi — broker)
    ↓
Celery Worker (tapşırığı icra edir)
```

### worker.py (core/worker.py)

```python
from celery import Celery
from src.core.config import settings

app = Celery(
    "worker",
    broker=settings.CELERY_BROKER_URL,
    backend=settings.CELERY_RESULT_BACKEND
)

@app.task
def send_login_message(email: str):
    print(f"Mail sent to {email}...")
    # Həqiqi e-poçt göndərmə kodu buraya gəlir
    return True
```

### Tapşırığı İşə Salmaq

```python
from src.core.worker import send_login_message

# .delay() ilə növbəyə əlavə edir, gözləmir
send_login_message.delay(user.email)
```

### Docker-da Worker

`docker-compose.yml`-də ayrı servis kimi təyin edilir:

```yaml
worker:
  build: .
  command: celery -A src.core.worker worker --loglevel=info
  volumes:
    - .:/app
  depends_on:
    - redis
```

### Həqiqi E-poçt Göndərmək

Test üçün **MailHog** istifadə edilə bilər:

```yaml
mailhog:
  image: mailhog/mailhog
  ports:
    - "8025:8025"   # Veb interfeysi
    - "1025:1025"   # SMTP
```

```python
import smtplib
from email.message import EmailMessage

@app.task
def send_welcome_email(to_email: str):
    msg = EmailMessage()
    msg["Subject"] = "Qeydiyyat Uğurlu"
    msg["From"] = "no-reply@talib.com"
    msg["To"] = to_email
    msg.set_content("Qeydiyyatınız üçün təşəkkür edirik!")

    with smtplib.SMTP("mailhog", 1025) as smtp:
        smtp.send_message(msg)
```

---

## main.py — Tətbiq Giriş Nöqtəsi

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from src.core.exception import AppBaseException
from src.users.router import router as users_router
from src.auth.router import router as auth_router

@asynccontextmanager
async def lifespan(app: FastAPI):
    yield
    await engine.dispose()  # Tətbiq bağlananda DB bağlantısını bağla

app = FastAPI(
    title=settings.APP_NAME,
    version=settings.APP_VERSION,
    debug=settings.DEBUG,
    lifespan=lifespan
)

# Qlobal exception handler-lar
@app.exception_handler(AppBaseException)
async def global_exception_handler(request: Request, exc: AppBaseException):
    return JSONResponse(status_code=exc.status_code, content={"detail": exc.message})

@app.exception_handler(Exception)
async def unexpected_exception_handler(request: Request, exc: Exception):
    logger.error("Unexpected error: %s", exc, exc_info=True)
    return JSONResponse(status_code=500, content={"detail": "Something went wrong"})

# Router-ları əlavə et
app.include_router(users_router, prefix="/api/v1")
app.include_router(auth_router, prefix="/api/v1")

@app.get("/healthcheck")
async def healthcheck():
    return {"status": "ok"}
```

---

## Öyrənilən Ən Yaxşı Təcrübələr

### Exception Handling
- Xam DB xətalarını (IntegrityError, SQL detalları) heç vaxt müştəriyə göndərmə
- Hər modulun öz domain exception-ları olmalıdır
- Qlobal handler ilə mərkəzləşdirilmiş idarəetmə
- Gözlənilməz xətalar loglanır, müştəriyə yalnız ümumi mesaj göndərilir

### Arxitektura
- Router sadə saxlanılır — `try/except` və iş qərarı içərmir
- Service qatında domain exception yaradılır
- CRUD qatı iş məntiqini bilmir

### Təhlükəsizlik
- Giriş xətasında "e-poçt yanlışdır" və ya "şifrə yanlışdır" ayrımı edilmir
- JWT payload-ına həssas məlumat qoyulmur
- `type` iddiası ilə access/refresh token ayrımı edilir
- Refresh token bitdikdə yenidən giriş vacibdir

### Səhifələmə
- `limit` və `offset` core-da təyin edilir, hər modul miras alır
- `apply_filters()` metodu dinamik WHERE şərti yaradır
- Yeni filtr əlavə etmək üçün yalnız sxemaya sahə əlavə etmək kifayətdir

### Marşrut Sıralaması
- Sabit path-lər (`/me`) dinamik path-lərdən (`/{id}`) əvvəl təyin edilməlidir
- Əks halda FastAPI yanlış uyğunluq tapır
