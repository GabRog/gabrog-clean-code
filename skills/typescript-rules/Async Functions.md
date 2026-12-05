1. Return promises directly - don't use `return await`.
2. Only use `await` when you need the value for further processing.
3. **Exception**: Use `return await` when inside a try-catch block and you need to catch errors from the promise. 

**Exception - use await in try-catch:**

```ts
async function getUser(id: string): Promise<User> {
  try {
    return await userRepository.findById(id);  // Needed to catch errors here
  } catch (error) {
    logger.error('Failed to fetch user', { id, error });
    throw error;
  }
}
```
