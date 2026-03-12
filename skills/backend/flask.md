# Flask Development Patterns

## Application Factory Pattern

### create_app()
The standard way to initialize Flask applications. Avoids global app state and enables testing with different configs:
```python
def create_app(config_name: str = "default") -> Flask:
    app = Flask(__name__, instance_relative_config=True)
    app.config.from_object(config[config_name])

    # Initialize extensions
    db.init_app(app)
    migrate.init_app(app, db)
    login_manager.init_app(app)

    # Register blueprints
    from .api import api_bp
    from .auth import auth_bp
    app.register_blueprint(api_bp, url_prefix="/api")
    app.register_blueprint(auth_bp, url_prefix="/auth")

    return app
```

### Extensions
Initialize extensions without the app, then bind in the factory:
```python
# extensions.py
db = SQLAlchemy()
migrate = Migrate()
login_manager = LoginManager()
```
This avoids circular imports and allows multiple app instances for testing.

## Blueprints

### Organizing by Feature
Each feature gets its own blueprint with routes, templates, and static files:
```
app/
  auth/
    __init__.py      # Blueprint creation
    routes.py        # Route handlers
    forms.py         # WTForms classes
    models.py        # Auth-related models
  api/
    __init__.py
    routes.py
    schemas.py       # Marshmallow/Pydantic schemas
```

### Blueprint Registration
```python
# auth/__init__.py
from flask import Blueprint
auth_bp = Blueprint("auth", __name__, template_folder="templates")
from . import routes  # Import routes after blueprint creation to avoid circular imports
```

### Nested Blueprints
Flask 2.0+ supports nesting for sub-modules:
```python
api_bp = Blueprint("api", __name__, url_prefix="/api")
users_bp = Blueprint("users", __name__, url_prefix="/users")
api_bp.register_blueprint(users_bp)
```

## SQLAlchemy Integration

### Model Definition
```python
class User(db.Model):
    __tablename__ = "users"
    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(255), unique=True, nullable=False, index=True)
    name = db.Column(db.String(100), nullable=False)
    orders = db.relationship("Order", back_populates="user", lazy="select")

    def to_dict(self) -> dict:
        return {"id": self.id, "email": self.email, "name": self.name}
```

### Session Management
Flask-SQLAlchemy manages sessions per request. The session is scoped to the app context and removed at the end of each request automatically.
```python
@app.route("/users", methods=["POST"])
def create_user():
    user = User(email=request.json["email"], name=request.json["name"])
    db.session.add(user)
    db.session.commit()
    return jsonify(user.to_dict()), 201
```
Always commit or rollback explicitly. Use `db.session.rollback()` in error handlers.

### Migrations with Alembic (Flask-Migrate)
```bash
flask db init          # One-time setup
flask db migrate -m "Add users table"
flask db upgrade       # Apply migrations
flask db downgrade     # Roll back one step
```
Always review generated migrations before applying. Auto-generated migrations miss renamed columns (they drop + create).

## Configuration

### Config Classes
```python
class Config:
    SECRET_KEY = os.environ.get("SECRET_KEY", "dev-key-change-me")
    SQLALCHEMY_TRACK_MODIFICATIONS = False

class DevelopmentConfig(Config):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = "sqlite:///dev.db"

class ProductionConfig(Config):
    SQLALCHEMY_DATABASE_URI = os.environ["DATABASE_URL"]

class TestingConfig(Config):
    TESTING = True
    SQLALCHEMY_DATABASE_URI = "sqlite:///:memory:"

config = {"development": DevelopmentConfig, "production": ProductionConfig, "testing": TestingConfig, "default": DevelopmentConfig}
```

### Instance Folder
Store secrets and local overrides in the `instance/` folder (gitignored):
```python
app = Flask(__name__, instance_relative_config=True)
app.config.from_pyfile("config.py", silent=True)  # Loads instance/config.py
```

## Testing

### Test Client
```python
@pytest.fixture
def app():
    app = create_app("testing")
    with app.app_context():
        db.create_all()
        yield app
        db.drop_all()

@pytest.fixture
def client(app):
    return app.test_client()

def test_create_user(client):
    response = client.post("/api/users", json={"email": "a@b.com", "name": "Test"})
    assert response.status_code == 201
    assert response.json["email"] == "a@b.com"
```

### Database Setup/Teardown
Use transactions for test isolation — start a transaction before each test, roll back after:
```python
@pytest.fixture(autouse=True)
def session(app):
    connection = db.engine.connect()
    transaction = connection.begin()
    db.session.configure(bind=connection)
    yield db.session
    transaction.rollback()
    connection.close()
```

## Error Handling

```python
@app.errorhandler(404)
def not_found(error):
    return jsonify({"error": "Resource not found"}), 404

@app.errorhandler(422)
def validation_error(error):
    return jsonify({"error": "Validation failed", "details": error.description}), 422

@app.errorhandler(Exception)
def internal_error(error):
    db.session.rollback()
    app.logger.error(f"Unhandled error: {error}", exc_info=True)
    return jsonify({"error": "Internal server error"}), 500
```

## Common Mistakes

1. **Circular imports**: The most common Flask issue. Solve by importing inside functions, using the factory pattern, or importing at the bottom of `__init__.py`.
2. **Application context issues**: Code outside a request (CLI commands, background tasks) needs `with app.app_context():`. Functions like `url_for()` and `db.session` require an active context.
3. **Not using the factory pattern**: Global `app = Flask(__name__)` makes testing with different configs impossible and causes import order headaches.
4. **Forgetting to commit**: SQLAlchemy sessions do not auto-commit. A `db.session.add()` without `db.session.commit()` does nothing.
5. **Blocking the process**: Flask's dev server is single-threaded by default. Use Gunicorn with workers in production. For async, use Flask 2.0+ async views or switch to Quart.
6. **Secret key in code**: Never hardcode `SECRET_KEY`. Load from environment variables. The default dev key should never reach production.
7. **Missing input validation**: `request.json` can be None if Content-Type is wrong. Always validate with `request.get_json(force=False)` and check the result.
