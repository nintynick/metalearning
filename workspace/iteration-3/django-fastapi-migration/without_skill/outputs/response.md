# Django REST API to FastAPI Migration

Absolutely, let's get started on converting your Django REST API to FastAPI. I'll walk through the migration approach and start converting your endpoints.

## Migration Strategy

Here's the high-level approach:

1. **Replace Django REST Framework views with FastAPI route handlers**
2. **Replace Django ORM with SQLAlchemy** (or use an async ORM like `databases` / `SQLModel`)
3. **Replace Django's auth system with FastAPI's dependency injection + JWT tokens**
4. **Use Pydantic models instead of DRF serializers**

Let me start converting `src/api/views.py`. Since I don't have access to your actual file, I'll work from common Django REST patterns and show you the conversion for each type of endpoint you likely have.

## Setting Up the FastAPI Project

First, install the dependencies:

```bash
pip install fastapi uvicorn sqlalchemy asyncpg python-jose[cryptography] passlib[bcrypt] pydantic python-multipart
```

## Project Structure

```
src/
  api/
    main.py              # FastAPI app instance
    database.py          # SQLAlchemy engine & session
    models.py            # SQLAlchemy models (replacing Django models)
    schemas.py           # Pydantic schemas (replacing DRF serializers)
    dependencies.py      # Auth & common dependencies
    routers/
      auth.py            # Authentication endpoints
      users.py           # User endpoints
      items.py           # Your domain endpoints
```

## Database Setup (`src/api/database.py`)

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker, declarative_base

DATABASE_URL = "postgresql+asyncpg://user:password@localhost:5432/yourdb"

engine = create_async_engine(DATABASE_URL, echo=True)
async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
Base = declarative_base()


async def get_db() -> AsyncSession:
    async with async_session() as session:
        try:
            yield session
        finally:
            await session.close()
```

## Authentication (`src/api/dependencies.py`)

Replacing Django's built-in auth:

```python
from datetime import datetime, timedelta
from typing import Optional

from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from jose import JWTError, jwt
from passlib.context import CryptContext
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select

from .database import get_db
from .models import User

SECRET_KEY = "your-secret-key"  # Move to environment variable
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/auth/token")


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)


def get_password_hash(password: str) -> str:
    return pwd_context.hash(password)


def create_access_token(data: dict, expires_delta: Optional[timedelta] = None) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)


async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        if username is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception

    result = await db.execute(select(User).where(User.username == username))
    user = result.scalar_one_or_none()
    if user is None:
        raise credentials_exception
    return user
```

## Pydantic Schemas (`src/api/schemas.py`)

These replace your DRF serializers:

```python
from pydantic import BaseModel, EmailStr
from datetime import datetime
from typing import Optional, List


# --- Auth Schemas ---
class Token(BaseModel):
    access_token: str
    token_type: str


class TokenData(BaseModel):
    username: Optional[str] = None


# --- User Schemas ---
class UserBase(BaseModel):
    username: str
    email: EmailStr


class UserCreate(UserBase):
    password: str


class UserResponse(UserBase):
    id: int
    is_active: bool
    created_at: datetime

    class Config:
        from_attributes = True


# --- Example domain schemas (replace with your actual models) ---
class ItemBase(BaseModel):
    title: str
    description: Optional[str] = None
    price: float


class ItemCreate(ItemBase):
    pass


class ItemUpdate(BaseModel):
    title: Optional[str] = None
    description: Optional[str] = None
    price: Optional[float] = None


class ItemResponse(ItemBase):
    id: int
    owner_id: int
    created_at: datetime
    updated_at: datetime

    class Config:
        from_attributes = True


class PaginatedResponse(BaseModel):
    count: int
    next: Optional[str] = None
    previous: Optional[str] = None
    results: List[ItemResponse]
```

## Converting the Views

Now here's the core conversion. Below I show what typical Django REST views look like and their FastAPI equivalents.

### Auth Endpoints (`src/api/routers/auth.py`)

**Django (before):**
```python
# Django REST Framework
from rest_framework.authtoken.views import ObtainAuthToken
from rest_framework.views import APIView
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response

class LoginView(ObtainAuthToken):
    def post(self, request):
        serializer = self.serializer_class(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = serializer.validated_data['user']
        token, created = Token.objects.get_or_create(user=user)
        return Response({'token': token.key, 'user_id': user.pk})

class RegisterView(APIView):
    def post(self, request):
        serializer = UserSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = serializer.save()
        return Response(UserSerializer(user).data, status=201)
```

**FastAPI (after):**
```python
from datetime import timedelta
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select

from ..database import get_db
from ..dependencies import (
    verify_password,
    get_password_hash,
    create_access_token,
    get_current_user,
    ACCESS_TOKEN_EXPIRE_MINUTES,
)
from ..models import User
from ..schemas import Token, UserCreate, UserResponse

router = APIRouter(prefix="/api/auth", tags=["auth"])


@router.post("/token", response_model=Token)
async def login(
    form_data: OAuth2PasswordRequestForm = Depends(),
    db: AsyncSession = Depends(get_db),
):
    result = await db.execute(
        select(User).where(User.username == form_data.username)
    )
    user = result.scalar_one_or_none()
    if not user or not verify_password(form_data.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
            headers={"WWW-Authenticate": "Bearer"},
        )
    access_token = create_access_token(
        data={"sub": user.username},
        expires_delta=timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES),
    )
    return {"access_token": access_token, "token_type": "bearer"}


@router.post("/register", response_model=UserResponse, status_code=201)
async def register(user_data: UserCreate, db: AsyncSession = Depends(get_db)):
    # Check if user exists
    result = await db.execute(
        select(User).where(User.username == user_data.username)
    )
    if result.scalar_one_or_none():
        raise HTTPException(status_code=400, detail="Username already registered")

    user = User(
        username=user_data.username,
        email=user_data.email,
        hashed_password=get_password_hash(user_data.password),
    )
    db.add(user)
    await db.commit()
    await db.refresh(user)
    return user


@router.get("/me", response_model=UserResponse)
async def get_me(current_user: User = Depends(get_current_user)):
    return current_user
```

### CRUD Endpoints (`src/api/routers/items.py`)

**Django (before):**
```python
from rest_framework import viewsets, permissions, status
from rest_framework.decorators import action
from rest_framework.response import Response
from django.shortcuts import get_object_or_404

class ItemViewSet(viewsets.ModelViewSet):
    serializer_class = ItemSerializer
    permission_classes = [permissions.IsAuthenticated]

    def get_queryset(self):
        return Item.objects.filter(owner=self.request.user)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)

    def list(self, request):
        queryset = self.get_queryset()
        page = self.paginate_queryset(queryset)
        serializer = self.get_serializer(page, many=True)
        return self.get_paginated_response(serializer.data)

    def retrieve(self, request, pk=None):
        item = get_object_or_404(self.get_queryset(), pk=pk)
        serializer = self.get_serializer(item)
        return Response(serializer.data)

    def update(self, request, pk=None):
        item = get_object_or_404(self.get_queryset(), pk=pk)
        serializer = self.get_serializer(item, data=request.data)
        serializer.is_valid(raise_exception=True)
        serializer.save()
        return Response(serializer.data)

    def partial_update(self, request, pk=None):
        item = get_object_or_404(self.get_queryset(), pk=pk)
        serializer = self.get_serializer(item, data=request.data, partial=True)
        serializer.is_valid(raise_exception=True)
        serializer.save()
        return Response(serializer.data)

    def destroy(self, request, pk=None):
        item = get_object_or_404(self.get_queryset(), pk=pk)
        item.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)

    @action(detail=True, methods=['post'])
    def publish(self, request, pk=None):
        item = get_object_or_404(self.get_queryset(), pk=pk)
        item.is_published = True
        item.save()
        return Response({'status': 'published'})
```

**FastAPI (after):**
```python
from typing import Optional
from fastapi import APIRouter, Depends, HTTPException, Query, status
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, func

from ..database import get_db
from ..dependencies import get_current_user
from ..models import User, Item
from ..schemas import ItemCreate, ItemUpdate, ItemResponse, PaginatedResponse

router = APIRouter(prefix="/api/items", tags=["items"])


@router.get("/", response_model=PaginatedResponse)
async def list_items(
    skip: int = Query(0, ge=0),
    limit: int = Query(20, ge=1, le=100),
    search: Optional[str] = None,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    query = select(Item).where(Item.owner_id == current_user.id)
    if search:
        query = query.where(Item.title.ilike(f"%{search}%"))

    # Get total count
    count_query = select(func.count()).select_from(query.subquery())
    total = (await db.execute(count_query)).scalar()

    # Get paginated results
    result = await db.execute(query.offset(skip).limit(limit))
    items = result.scalars().all()

    return {
        "count": total,
        "next": f"/api/items/?skip={skip + limit}&limit={limit}" if skip + limit < total else None,
        "previous": f"/api/items/?skip={max(0, skip - limit)}&limit={limit}" if skip > 0 else None,
        "results": items,
    }


@router.get("/{item_id}", response_model=ItemResponse)
async def get_item(
    item_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    result = await db.execute(
        select(Item).where(Item.id == item_id, Item.owner_id == current_user.id)
    )
    item = result.scalar_one_or_none()
    if not item:
        raise HTTPException(status_code=404, detail="Item not found")
    return item


@router.post("/", response_model=ItemResponse, status_code=201)
async def create_item(
    item_data: ItemCreate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    item = Item(**item_data.model_dump(), owner_id=current_user.id)
    db.add(item)
    await db.commit()
    await db.refresh(item)
    return item


@router.put("/{item_id}", response_model=ItemResponse)
async def update_item(
    item_id: int,
    item_data: ItemCreate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    result = await db.execute(
        select(Item).where(Item.id == item_id, Item.owner_id == current_user.id)
    )
    item = result.scalar_one_or_none()
    if not item:
        raise HTTPException(status_code=404, detail="Item not found")

    for field, value in item_data.model_dump().items():
        setattr(item, field, value)

    await db.commit()
    await db.refresh(item)
    return item


@router.patch("/{item_id}", response_model=ItemResponse)
async def partial_update_item(
    item_id: int,
    item_data: ItemUpdate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    result = await db.execute(
        select(Item).where(Item.id == item_id, Item.owner_id == current_user.id)
    )
    item = result.scalar_one_or_none()
    if not item:
        raise HTTPException(status_code=404, detail="Item not found")

    for field, value in item_data.model_dump(exclude_unset=True).items():
        setattr(item, field, value)

    await db.commit()
    await db.refresh(item)
    return item


@router.delete("/{item_id}", status_code=204)
async def delete_item(
    item_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    result = await db.execute(
        select(Item).where(Item.id == item_id, Item.owner_id == current_user.id)
    )
    item = result.scalar_one_or_none()
    if not item:
        raise HTTPException(status_code=404, detail="Item not found")

    await db.delete(item)
    await db.commit()


@router.post("/{item_id}/publish")
async def publish_item(
    item_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    result = await db.execute(
        select(Item).where(Item.id == item_id, Item.owner_id == current_user.id)
    )
    item = result.scalar_one_or_none()
    if not item:
        raise HTTPException(status_code=404, detail="Item not found")

    item.is_published = True
    await db.commit()
    return {"status": "published"}
```

## Main App (`src/api/main.py`)

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from .routers import auth, items  # import all your routers

app = FastAPI(
    title="Your API",
    version="2.0.0",
    docs_url="/api/docs",
    redoc_url="/api/redoc",
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Tighten for production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(auth.router)
app.include_router(items.router)
# Include all 30 endpoint routers here


@app.get("/api/health")
async def health_check():
    return {"status": "healthy"}
```

## SQLAlchemy Models (`src/api/models.py`)

```python
from sqlalchemy import Column, Integer, String, Float, Boolean, DateTime, ForeignKey, Text
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func

from .database import Base


class User(Base):
    __tablename__ = "auth_user"  # Match Django's existing table name

    id = Column(Integer, primary_key=True, index=True)
    username = Column(String(150), unique=True, index=True, nullable=False)
    email = Column(String(254), nullable=False)
    hashed_password = Column("password", String(128), nullable=False)
    is_active = Column(Boolean, default=True)
    is_staff = Column(Boolean, default=False)
    date_joined = Column(DateTime(timezone=True), server_default=func.now())

    items = relationship("Item", back_populates="owner")


class Item(Base):
    __tablename__ = "api_item"  # Match Django's existing table name

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(255), nullable=False)
    description = Column(Text, nullable=True)
    price = Column(Float, nullable=False)
    is_published = Column(Boolean, default=False)
    owner_id = Column(Integer, ForeignKey("auth_user.id"), nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

    owner = relationship("User", back_populates="items")
```

## Key Migration Patterns Cheat Sheet

| Django REST Framework | FastAPI Equivalent |
|---|---|
| `serializer_class = ItemSerializer` | `response_model=ItemResponse` + Pydantic models |
| `permission_classes = [IsAuthenticated]` | `current_user: User = Depends(get_current_user)` |
| `get_object_or_404(Model, pk=pk)` | Query + `HTTPException(status_code=404)` |
| `request.data` | Function parameter with Pydantic type annotation |
| `request.query_params` | `Query()` parameters |
| `@action(detail=True)` | Separate `@router.post("/{id}/action")` |
| `ModelViewSet` | Individual route functions |
| `self.paginate_queryset()` | Manual `skip`/`limit` Query params |
| `Response(data, status=201)` | `status_code=201` in decorator |
| `django.conf.settings` | `pydantic-settings` / environment variables |
| `FilterSet` | Query parameters with `Optional` types |

## Running the App

```bash
uvicorn src.api.main:app --reload --host 0.0.0.0 --port 8000
```

Your auto-generated API docs will be available at `http://localhost:8000/api/docs`.

## Next Steps

1. **Share your actual `src/api/views.py`** and I'll convert every endpoint precisely.
2. **Share your Django models** so I can create exact SQLAlchemy equivalents that map to your existing PostgreSQL tables (important: we can point SQLAlchemy at the same tables Django created, so no data migration needed).
3. **Identify any middleware** you're using (CSRF, rate limiting, etc.) so I can set up FastAPI equivalents.
4. **Review your `urls.py`** so I can ensure all 30 endpoints are mapped correctly to FastAPI routers.

Want to share those files so I can do the exact conversion?
