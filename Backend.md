# Backend Documentation

## Contents
1. [Overview](#overview)
2. [Tech Stack](#tech-stack)
3. [API](#Api)
4. [Project Structure](#project-structure)
5. [Core Components](#core-components)

## Overview 
The backend is built on `Django` and is organized in a standard Django project structure. `settings.py` is configured to deploy the site in a local environment.


## Tech Stack

- Python 3.9.6
- Django 4.2.23
- django_rest_framework 3.16.0
- django_rest_framework_simplejwt 5.5.0

(See requirements.txt for further dependencies)

## API

### Authentication Endpoints
| Endpoint | Method | Description | Request Body | Response |
|----------|---------|------------|--------------|-----------|
| `/api/users/register/` | POST | Register new user | `{username, email, password, confirmPassword}` | User data |
| `/api/users/login/` | POST | User login | `{username, password}` | `{access, user_data}` |
| `/api/users/logout/` | POST | User logout | - | Success message |
| `/api/users/refresh/` | POST | Refresh access token | - | `{access}` |

### Glyph Endpoints
| Endpoint | Method | Description | Auth Required |
|----------|---------|------------|---------------|
| `/api/glyphs/create/` | POST | Create new glyph | Yes |
| `/api/glyphs/:uuid/` | GET | Get glyph details | Yes |
| `/api/glyphs/explore/` | GET | List all glyphs | No |

## Project Structure

### Apps

`backend` has 2 apps + 1 submodule:

1. `glyphs` – Defines Glyph structure(model), interactions with glyphs(views).
   1. E.g `CreateGlyph`, `ReadGlyph`, `RetrieveGlyph`, `ListGlyphs` etc.
2. `users` – User management. Users table(model), views, serializers.
   1. E.g `UserTokenObtainPair`, `UserRefreshToken`, `UserLogout`
3. `gyza` – External repository with core encryption/decryption logic.

Will dive deeper in the next section.

### Directory Structure

```aiignore
../backend
├── Backend.md
├── db.sqlite3
├── glyphs
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   │   ├── 0001_initial.py
│   │   ├── 0002_initial.py
│   │   └── __init__.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── gyza_backend
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
├── media
│   └── glyph_images
│       ├── glyp.png
│       ├── glyp_2cVkGAU.png
│       └── glyp_yYa4bs3.png
├── requirements.txt
├── submods
│   ├── Glyph
│   │   ├── __init__.py
│   │   ├── encrypt.py
│   │   ├── glyph.py
│   │   ├── kdf.py
│   │   └── pixelmap.py
│   ├── README.md
│   ├── example
│   │   ├── glyph.png
│   │   ├── image.jpg
│   │   └── plaintext
│   ├── gyza.egg-info
│   │   ├── PKG-INFO
│   │   ├── SOURCES.txt
│   │   ├── dependency_links.txt
│   │   ├── requires.txt
│   │   └── top_level.txt
│   ├── pyproject.toml
│   └── requirements.txt
└── users
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── migrations
    │   ├── 0001_initial.py
    │   └── __init__.py
    ├── models.py
    ├── serializers.py
    ├── tests.py
    ├── urls.py
    └── views.py

```

## Core Components

An in-depth overview of core components of the backend. It has a standard django project format, so refer https://docs.djangoproject.com/en/5.2/.

That said,

1. `./backend/gyza_backend/` - main project directory. 
2. `./backend/glyphs/` - glyphs app
3. `./backend/users/` - users app
4. `./backend/submods/` - core_gyza submodule
5. `./backend/media/` - glyphs media storage

### 1. `glyphs`

#### model

This defines schema for `glyphs` table.
```aiignore
class Glyph(models.Model):
    id = models.UUIDField(
        primary_key=True, default=uuid.uuid4, editable=False
    )
    author = models.ForeignKey(CustomUser, on_delete=models.CASCADE)
    title = models.TextField(max_length=100)
    image = models.ImageField(upload_to='glyph_images/')
    created_at = models.DateTimeField(auto_now_add=True)
    def __str__(self):
        return self.title
```

#### views
Using views from `rest_framework.generics`

- `class CreateGlyph(generics.CreateAPIView)`
    ```aiignore
    class CreateGlyph(generics.CreateAPIView):
        permission_classes = [IsAuthenticated]

        queryset =  Glyph.objects.all()
        serializer_class = CreateGlyphSerializer
    ```

- `class ReadGlyph(APIView)`
 
    Handles the decryption and reading of a glyph based on a provided key.

    This class defines an endpoint for decrypting and reading specific glyph images using a unique UUID and a decryption key provided in the request body. It ensures only authenticated users can access its functionality. The decrypted content is returned on successful decryption; otherwise, appropriate error responses are returned.



#### serializers
Using serializers from `rest_framework.serializers`

- `class CreateGlyphSerializer(serializers.ModelSerializer):`
    
  - Serializer class for creating Glyph objects.

      This serializer is used for handling the creation of Glyph objects,
      which involves processing image data, encrypting input plaintext using
      a provided key, and storing the resulting secured image in the database.

      - :ivar plaintext: Temporary plaintext field for encryption, not stored in the database.
      - :type plaintext: str
      - :ivar key: Temporary key field for encryption, not stored in the database.
      - :type key: str
- `class GlyphSerializer(serializers.ModelSerializer):`
    
  - Handles serialization and deserialization of Glyph model instances for data exchange.

      This serializer is typically used for converting Glyph model instances into a JSON-compatible 
      form and vice versa. It includes specific fields for representation and handles relationships 
      like the author's username separately. The serializer ensures proper conversion of data types 
      and enforces restrictions such as read-only fields where necessary.

    - :ivar author: Read-only field representing the username of the Glyph's author.
    - :type author: str
    
### 2. `users`

#### model

Inherits `Abstract_user` from `django.contrib.auth.models`. Defines schema for users table.

```aiignore
class CustomUser(AbstractUser):
    pass
```

#### views

Using views from `rest_framework_simplejwt.views`

- `class UserTokenObtainPairView(TokenObtainPairView)`
  - Subclass of TokenObtainPairView for handling user token authentication.

    This class customizes the token obtain pair functionality to set the
    refresh token as an HTTP-only cookie and removes the token from the response
    data to ensure more secure handling of token storage on the client-side.

    - :ivar serializer_class: Serializer class used for creating and validating
        token pair data.
    - :type serializer_class: Type[UserTokenObtainPairSerializer]
- `class UserRegisterView(generics.CreateAPIView)`
  - API view for user registration.

    This class-based view enables creating a new instance of the CustomUser
    model using the specified serializer. It utilizes Django REST Framework's
    generic CreateAPIView to handle POST requests for user registration.
- `class UserLogoutView(APIView)`
  - Provides functionality for user logout.

    This class handles the logout process for authenticated users by deleting
    the `refresh_token` cookie from the client.

    - :ivar permission_classes: Specifies the permissions required for this view.
    - :type permission_classes: list

#### serializers

- `class RegisterSerializer(serializers.ModelSerializer)`
  - Serializer for user registration.

    This serializer is used for user registration, including `regex` password validation 
    and confirmation of password. Password fields are set to write-only for security.
  
    Server side validation is implemented with `validate_password()`

    - :ivar confirmPassword: Field for confirming password during registration.
    - :type confirmPassword: serializers.CharField
- `class UserTokenObtainPairSerializer(TokenObtainPairSerializer)`
  - Serializer class for obtaining user-specific token pairs with added custom claims.

    This class extends the TokenObtainPairSerializer to include additional user-specific 
    information in the generated access and refresh tokens. This facilitates an enhanced 
    authentication flow where user details can be sent along with the tokens.

### 3. `gyza` :submodule

`./backend/submods/` - Core Steganography logic.

see https://github.com/kounterSD/Gyza for more information.



