# Coding style document

## Typescript/javascript:
- https://typescript-eslint.io/rules/ 

## HTML/CSS style guide
- https://google.github.io/styleguide/htmlcssguide.html 

## YAML
- https://docs.gitlab.com/ee/ci/yaml/ 


# React Code Styling Guide


## File and Folder Structure
   Component Files: Each component should be in its own file, using PascalCase naming (e.g., UserProfile.js).
   Folders: Organize files by feature or function (e.g., components, pages, hooks, utils, etc.).
   File Extensions: Use .js for JavaScript files and .jsx only if the file contains JSX.

## Naming Conventions
   Component Names: Use PascalCase for React components (e.g., UserProfile, LoginForm).
   Variables and Functions: Use camelCase (e.g., handleSubmit, isLoggedIn).
   Constants: Use UPPERCASE with underscores (e.g., API_BASE_URL).
   Props: Keep prop names descriptive and in camelCase (e.g., onSubmit, userList). 
   
## Component Structure
   Functional Components: Use functional components with hooks instead of class components.
   Prop Destructuring: Destructure props directly in the function parameters to improve readability.
   Return Statement: Avoid excessive nesting. Return the JSX directly or use helper functions to break down complex logic.

Example:

```js
const UserProfile = ({ user, onLogout }) => {
return (
    <Box>
        <Typography variant="h6">{user.name}</Typography>
        <Button onClick={onLogout}>Logout</Button>
    </Box>
   );
};
```

## Styling with Material UI
   sx Prop: Prefer the sx prop for styling components directly within JSX. This approach keeps styles closer to the elements they modify.
   Theming: Use theme values for colors, typography, spacing, and breakpoints to maintain consistency (e.g., theme.spacing(2)).
   Styled Components: Use Material UI’s styled utility for reusable or complex styles.
   
Example:

```js
import { Box, Button, Typography } from '@mui/material';

const ProfileBox = styled(Box)(({ theme }) => ({
    padding: theme.spacing(2),
    backgroundColor: theme.palette.background.default,
}));

const UserProfile = ({ user }) => (
    <ProfileBox>
        <Typography variant="h6">{user.name}</Typography>
        <Button sx={{ mt: 2 }} color="primary" variant="contained">
            View Profile
        </Button>
    </ProfileBox>
);
```

## Imports and Exports
   Import Order: Follow this order for imports:
   Core Libraries: React, useState, etc.
   Third-Party Libraries: Material UI, lodash, etc.
   Internal Modules: Custom hooks, utils, or components.
   Named Exports: Prefer named exports over default exports, making it easier to refactor and maintain imports.
  
Example:
    
```js
import React from 'react';
import { Box, Typography } from '@mui/material';
import { fetchUserData } from '../utils/api';

export const UserProfile = () => { /* Component Code */ };
```

## JSX Formatting
   Self-Closing Tags: For components or elements without children, use self-closing tags (e.g., <Box />).
   Attribute Formatting: For multiple attributes, place each attribute on a new line for readability.
   Conditional Rendering: Use short-circuit (&&) or ternary operators for conditional rendering, and avoid complex expressions directly in JSX.
   
Example:

```js
return (
    <Box>
        {isLoggedIn ? (
            <Typography>Welcome back, {user.name}</Typography>
        ) : (
            <Typography>Please log in</Typography>
        )}
    </Box>
);
```
## Hooks Usage
   State Hooks: Use useState for component-level state. Name state variables clearly (e.g., userData, isLoading).
   Effect Hooks: Use useEffect for side effects, and clean up effects when necessary. Keep dependencies minimal and clearly defined.
   Custom Hooks: Abstract reusable logic into custom hooks with a descriptive name (e.g., useFetchData, useAuth).
   
Example:

```js
import { useState, useEffect } from 'react';

const useFetchData = (url) => {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        fetch(url)
            .then((response) => response.json())
            .then((data) => {
                setData(data);
                setLoading(false);
            });
    }, [url]);

    return { data, loading };
};
```

## Error Handling and Loading States
   Error Boundaries: Handle errors gracefully by providing feedback to the user (e.g., error messages or fallback UI).
   Loading Indicators: Show loading indicators (e.g., spinners) during data fetching to improve UX.
   Conditionally Render Content: Avoid rendering content until data is fully loaded.
  
Example:

```js
return (
    <Box>
        {loading ? <CircularProgress /> : <Typography>{data}</Typography>}
    </Box>
);
```

## Code Comments
   When to Comment: Only comment on complex logic or non-obvious code. Avoid redundant comments.
   Comment Style: Use // for single-line comments and /* ... */ for block comments, explaining why something is done, not just what it does. 
   
## Code Consistency and Linting
ESLint and Prettier: Use ESLint and Prettier to enforce code consistency across the project. 
    Configure rules specific to React and Material UI.
    Consistent Prop Order: Order props logically, typically with key props (e.g., id, key) first, followed by structural props (sx, className, etc.), then event handlers (onClick, onChange).

## File and Component Cleanliness
Single Responsibility Principle: Keep components focused; each component should ideally do one thing.
    Limit Component Length: For readability, aim to keep components under 200 lines. If a component grows beyond this, consider breaking it into smaller components.
    Avoid Inline Functions: Avoid defining functions directly in JSX as props (e.g., onClick={() => ...}). Define them outside JSX when possible.
    Example Component Structure
    
Example:

```js
import React from 'react';
import { Box, Button, Typography } from '@mui/material';
import { useNavigate } from 'react-router-dom';

const ActionButton = ({ label, route }) => {
    const navigate = useNavigate();

    const handleClick = () => {
        navigate(route);
    };

    return (
        <Button variant="contained" onClick={handleClick} sx={{ width: '100%', mt: 2 }}>
            {label}
        </Button>
    );
};

export const LandingPage = () => {
    return (
        <Box component="main" sx={{ display: 'flex', flexDirection: 'column', alignItems: 'center', minHeight: '100vh' }}>
            <Typography variant="h1" sx={{ fontWeight: 'bold', mb: 4 }}>
                Welcome to Our Site
            </Typography>
            <ActionButton label="Get Started" route="/start" />
        </Box>
    );
};
```
