# Rules without examples

1. 
2. **Use enums for fixed sets of values**: enums make the code more readable and less error-prone by providing fixed set of values that can be used, reducing the chance of typos and invalid values.
3. **Modularize the code**: Break the code into smaller, reusable modules or functions to make it cleaner and easier to manage.



# Rules with examples 
## Convention over configuration 

**Rule**: By default use folders: 
- `/config`,
- `/pages`,
- `/components`, 
- `/services`,  
- `/types`,
- `/helpers`,
- `/specs`,
- `/fixtures`.

```typescript
// Instead of custom paths in tsconfig  
import { Button } from '@components/Button';

// tsconfig.json
"compilerOptions": {
        "baseUrl": "src", // This must be specified if "paths" is.
         ...
        "paths": {
            "@components/*": ["path/to/components"]
        },
        ...
```

## Single Source of Truth

```typescript
// constants.ts  
export const API_BASE = "https://api.example.com";  
  
// Anywhere  
fetch(`${API_BASE}/users`);
```

## Immutability

```typescript
// Bad: Mutation  
user.age++;  
  
// Good: Immutable  
const updatedUser = { ...user, age: user.age + 1 };
```


Do not use comments - the code should be self-commenting.


Coś o tym, że nie stosuj workaroundów - jeśli coś nie działa poprawnie, to test powinien sfailować. 