# FastAPI Development Patterns

## Dependency Injection

### Depends()
The core pattern for shared logic (database sessions, auth, pagination, config):
```python
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with async_session() as session:
        yield session

@router.get("/users/{user_id}")
async def get_user(user_id: int, db: AsyncSession = Depends(get_db)):
    ...
```

### Sub-Dependencies
Dependencies can depend on other dependencies. FastAPI resolves the full graph:
```python
async def get_current_user(token: str = Depends(oauth2_scheme), db = Depends(get_db)) -> User:
    ...

async def get_admin_user(user: User = Depends(get_current_user)) -> User:
    if not user.is_admin:
        raise HTTPException(403)
    return user
```

### Overrides for Testing
Replace dependencies in tests without touching production code:
```python
app.dependency_overrides[get_db] = lambda: test_db_session
app.dependency_overrides[get_current_user] = lambda: fake_user
```
Always clean up overrides after tests: `app.dependency_overrides.clear()`.

## Pydantic Models

### Request / Response Separation
Create distinct models for input and output. Never expose database models directly:
```python
class UserCreate(BaseModel):
    email: EmailStr
    password: str

class UserResponse(BaseModel):
    id: int
    email: EmailStr
    created_at: datetime
    model_config = ConfigDict(from_attributes=True)
```

### Custom Validators
```python
class OrderCreate(BaseModel):
    quantity: int
    price: Decimal

    @field_validator("quantity")
    @classmethod
    def quantity_positive(cls, v: int) -> int:
        if v <= 0:
            raise ValueError("Quantity must be positive")
        return v
```

### Nested Models
Pydantic handles nested validation automatically:
```python
class Address(BaseModel):
    street: str
    city: str

class UserCreate(BaseModel):
    name: str
    addresses: list[Address]
```

## Async Patterns

### When to Use async vs sync
- **async def**: For I/O-bound operations using async libraries (asyncpg, httpx, aiofiles).
- **def** (sync): For CPU-bound work or libraries without async support. FastAPI runs sync endpoints in a threadpool automatically.
- **NEVER** call blocking I/O (requests.get, time.sleep, synchronous DB drivers) inside an `async def` endpoint. This blocks the entire event loop. Either use the sync version of the function or run it in a threadpool with `asyncio.to_thread()`.

### Background Tasks
For work that should happen after the response is sent:
```python
@router.post("/orders")
async def create_order(order: OrderCreate, background_tasks: BackgroundTasks):
    result = await save_order(order)
    background_tasks.add_task(send_confirmation_email, result.id)
    return result
```

### Lifespan Events
Initialize and clean up resources (DB pools, HTTP clients, caches):
```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    app.state.http_client = httpx.AsyncClient()
    yield
    # Shutdown
    await app.state.http_client.aclose()

app = FastAPI(lifespan=lifespan)
```

## Middleware and Exception Handlers

### Custom Exception Handler
```python
class NotFoundError(Exception):
    def __init__(self, entity: str, id: Any):
        self.entity = entity
        self.id = id

@app.exception_handler(NotFoundError)
async def not_found_handler(request: Request, exc: NotFoundError):
    return JSONResponse(status_code=404, content={"detail": f"{exc.entity} {exc.id} not found"})
```

### Middleware
Use for cross-cutting concerns (timing, CORS, request IDs):
```python
@app.middleware("http")
async def add_request_id(request: Request, call_next):
    request_id = uuid4().hex
    request.state.request_id = request_id
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    return response
```

## Authentication

### JWT Flow
```python
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")

async def get_current_user(token: str = Depends(oauth2_scheme)) -> User:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        user = await get_user_by_id(payload["sub"])
    except (JWTError, KeyError):
        raise HTTPException(status_code=401, detail="Invalid token")
    if user is None:
        raise HTTPException(status_code=401, detail="User not found")
    return user
```

## File Structure

```
src/
  main.py              # App creation, lifespan, middleware
  config.py            # Settings via pydantic-settings
  api/
    __init__.py
    router.py           # Main APIRouter that includes sub-routers
    users.py            # /users endpoints
    orders.py           # /orders endpoints
    deps.py             # Shared dependencies (get_db, get_current_user)
  models/
    database.py         # SQLAlchemy models
    schemas.py          # Pydantic request/response models
  services/
    user_service.py     # Business logic
    order_service.py
  core/
    security.py         # JWT, hashing
    exceptions.py       # Custom exception classes
```

## Common Mistakes

1. **Blocking calls in async endpoints**: Using `requests`, `time.sleep`, or synchronous ORMs in `async def` blocks the event loop for ALL concurrent requests. Use async alternatives or `def` endpoints.
2. **N+1 queries with SQLAlchemy**: Use `selectinload()` or `joinedload()` for relationships. Profile with SQL logging enabled.
3. **Missing response_model**: Always specify `response_model` on endpoints to control serialization, strip internal fields, and generate accurate OpenAPI docs.
4. **Not using status codes**: Return `status_code=201` for creation, `204` for deletion. Do not return 200 for everything.
5. **Fat endpoints**: Move business logic into service functions. Endpoints should validate input, call a service, and return a response.
6. **Forgetting CORS middleware**: If your frontend is on a different origin, add `CORSMiddleware` early in development.
