# Frontend Documentation

## Contents
1. [Project Overview](#project-overview)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Core Components](#core-components)
5. [Configuration Files](#configuration-files)
6. [Styling](#styling)
7. [Error Handling](#error-handling)

## Project Overview
This is a React-based frontend for Gyza - a visual diary for encrypted thoughts. The project uses TypeScript and is built with Vite, providing a modern and efficient development environment.

## Tech Stack
- React 19.1.0
- TypeScript 5.8.3
- Vite 7.0.0
- TailwindCSS 4.1.11
- React Router 7.6.3
- Axios 1.10.0
- DaisyUI 5.0.46

## Project Structure

```
.
├── FrontendDocumentation.md
├── README.md
├── eslint.config.js
├── index.html
├── node_modules 
├── package-lock.json
├── package.json
├── public
│   ├── gyza-logo.png
│   └── vite.svg
├── src
│   ├── App.tsx
│   ├── assets
│   │   ├── fonts
│   │   │   ├── 1001fonts-fetteegyptienne-eula.txt
│   │   │   ├── EGYPTIEN.TTF
│   │   │   └── FetteEgyptienne.ttf
│   │   └── react.svg
├── src
│   ├── components
│   │   ├── Footer.tsx
│   │   ├── GlyphCard.tsx
│   │   └── Navbar.tsx
│   ├── contexts
│   │   └── UserContext.tsx
│   ├── css
│   │   └── App.css
│   ├── main.tsx
│   ├── pages
│   │   ├── Explore.tsx
│   │   ├── GlyphCreate.tsx
│   │   ├── GlyphDetail.tsx
│   │   ├── Landing.tsx
│   │   ├── Login.tsx
│   │   └── Register.tsx
│   ├── utils
│   │   ├── ProtectedRoute.tsx
│   │   └── axios.tsx
│   └── vite-env.d.ts
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts

```

## Core Components

### Pages
- `Landing` - The initial landing page
- `Register` - User registration page with form validation
- `Login` - User authentication page
- `Explore` - Main feed/exploration page
- `GlyphDetail` - Individual glyph viewing page
- `GlyphCreate` - Protected page for creating new glyphs

### Routing
```
/ -> Redirects to /landing

/landing -> Landing page 

/register -> Registration page 

/login -> Login page 

/explore -> Exploration feed 

/glyph/create/ -> Protected route for glyph creation 

/glyph/:uuid -> Individual glyph view
```


### Authentication
- JWT token-based authentication
- Token storage:
    - `access` token --> localStorage
    - `refresh` token --> HttpOnly Cookie
- **`Axios interceptors`** to handle _token expiry_ and _refresh_. See `./frontend/src/utils/axios.tsx`
- Protected routes using `ProtectedRoute` component (Client Side security).
- All data wiped on logout()- tokens, userdata, cookies 

### UserContext
- See `./frontend/src/contexts/UserContext.tsx`
- Tracks User `AuthState`.
- _User Data_ is stored in `UserContext` and `localStorage` for persistence.
  - ```aiignore
    interface UserContextProps{
    user: User | null;
    isLoggedIn: boolean;
    login: (user: User) => void;
    logout: () => void;
    }
    ```
  - ```aiignore
    const login = (user: User) => {
        setUser(user);
        localStorage.setItem('user', JSON.stringify(user));
    }

    const logout = async () => {
        // requests /users/logout/ to clear refresh_token cookie.
        const response = await api.post('/users/logout/', {}, {withCredentials:true})
        console.log(response.data);

        // Clear localStorage
        setUser(null);
        localStorage.removeItem('user');
        localStorage.removeItem('access');
    }
    const isLoggedIn = !!localStorage.getItem('user') || !!user;
    ```
- Custom Hook `useUser()` can be used to feed and read `UserContext()`. 

### API Integration
- Backend API endpoint: `http://localhost:8000/api/`
- Authentication endpoints:
    - Register: `POST /api/users/register/`
    - Login: `POST /api/users/login/`
- 

## Configuration Files
- `tsconfig.json` - TypeScript configuration
- `vite.config.ts` - Vite bundler configuration
- `eslint.config.js` - ESLint rules and settings
- `tsconfig.app.json` - App-specific TypeScript settings
- `tsconfig.node.json` - Node-specific TypeScript settings

## Styling
- TailwindCSS with DaisyUI components
- Custom CSS in `src/css/App.css`
- Responsive design with mobile-first approach
- Dark theme with custom color palette
- Glassmorphism effects for modals and cards

## Error Handling
1. **API Errors**
   - Console logging for debugging
   - User-friendly error messages

2. **Form Validation**
   - Input validation
   - Password matching
   - Required field checks

3. **Authentication**
   - Token expiration handling
   - Invalid credential management
   - Automatic logout on session expiry
