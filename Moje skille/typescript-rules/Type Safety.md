**Never use `any` except as an absolute last resort**: 
- `any` types should be avoided as it bypasses the compiler checks,
- use explicit types and avoid `any`,
- use generic types to maintain type safety in reusable code.
**Prefer explicit type definitions over inline typing**: 
- define types or interfaces for complex parameter types,
- inline types make function signatures unwieldy and hard to read,
- use inline types only for very simple cases (primitives, single-property objects)

**Good (explicit type definitions):**

```ts
interface CreateUserParams {
  name: string;
  email: string;
  age: number;
  preferences: {
    newsletter: boolean;
    notifications: boolean;
  };
}

function createUser(params: CreateUserParams): User {
  // Implementation
}

// Type is reusable and testable
const userData: CreateUserParams = {
  name: 'John',
  email: 'john@example.com',
  age: 30,
  preferences: {
    newsletter: true,
    notifications: false
  }
};
```

**Bad (inline typing makes signature unwieldy):**

```ts
function createUser(params: {
  name: string;
  email: string;
  age: number;
  preferences: {
    newsletter: boolean;
    notifications: boolean;
  };
}): User {
  // Implementation
}

// Cannot reuse the type, harder to test
```

**Good (inline typing for simple cases):**

```ts
function calculateTotal(items: { price: number }[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}

function greet(user: { name: string }): string {
  return `Hello, ${user.name}`;
}
```

**Good (explicit types):**

```ts
interface User {
  id: string;
  name: string;
  email: string;
  age: number;
}

function createUser(data: User): User {
  return { ...data };
}

function processData(value: unknown): string {
  if (typeof value === 'string') {
    return value.toUpperCase();
  }
  throw new Error('Expected string');
}
```

**Bad (using any):**

```ts
function createUser(data: any): any {  // Lost all type safety
  return { ...data };
}

function processData(value: any): any {  // No type checking
  return value.toUpperCase();  // Runtime error if value isn't string
}
```

**Good (generic types maintain safety):**

```ts
function findById<T extends { id: string }>(items: T[], id: string): T | undefined {
  return items.find(item => item.id === id);
}

const user = findById(users, '123');  // Type is User | undefined
const order = findById(orders, '456');  // Type is Order | undefined
```

**Bad (any loses type information):**

```ts
function findById(items: any[], id: string): any {
  return items.find(item => item.id === id);
}

const user = findById(users, '123');  // Type is any - no safety
const order = findById(orders, '456');  // Type is any - no safety
```

**Good (wrapping third-party any):**

```ts
import { poorlyTypedLibrary } from 'some-library';

interface LibraryResponse {
  data: string;
  status: number;
}

function callLibrary(input: string): LibraryResponse {
  const result: any = poorlyTypedLibrary.call(input);  // Last resort any
  // Immediately convert to proper types
  return {
    data: String(result.data),
    status: Number(result.status)
  };
}
```