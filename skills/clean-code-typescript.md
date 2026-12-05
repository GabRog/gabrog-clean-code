**Modularize the code**: Break the code into smaller, reusable modules or functions to make it cleaner and easier to manage.
## Fixed sets of values

1. Never use a raw string or number for a value from a fixed set (roles, statuses, routes, environment names). Give the set a name.
2. Use a string enum when the set is used in more than one file. Put it in `/types`, named in the singular, PascalCase: `UserRole`, `OrderStatus`.
3. Use a string literal union when the set is used in only one place, such as a single function's parameter.
4. Give every enum member an explicit string value equal to the real domain value. No numeric enums. No `const enum`.
5. Do not branch on an enum with `switch` or `if`/`else` chains. Use a `Record<Enum, ...>` lookup, or one function per value (see Conditional logic).

```ts
// types/user-role.ts
export enum UserRole {
  Admin = 'admin',
  Editor = 'editor',
  Viewer = 'viewer',
}

// pages/dashboard.page.ts
const landingPathByRole: Record<UserRole, string> = {
  [UserRole.Admin]: '/admin',
  [UserRole.Editor]: '/editor',
  [UserRole.Viewer]: '/home',
};
```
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
