Each worker process is assigned two ids:
- unique worker index, that starts with `0` - you can read it from `process.env.TEST_WORKER_INDEX` or access through `workerIndex`
- parallel index that is between `0` and `workers-1` - you can read it from `process.env.TEST_PARALLEL_INDEX` or access through `testInfo.parallelIndex`

### Isolate test data between parallel workers
---
Isolate user data in the database between test running on different workers by leveraging worker index variables mentioned above. 
All tests run by the worker reuse the same user.

To use database this way, create `dbUserName` fixture and initialize a new user in the database.

```ts
// playwright/fixtures.ts

import { test as baseTest, expect } from '@playwright/test';  
// Import project utils for managing users in the test database.  
import { createUserInTestDatabase, deleteUserFromTestDatabase } from './my-db-utils';  

export * from '@playwright/test';  
export const test = baseTest.extend<{}, { dbUserName: string }>({  
	// Returns db user name unique for the worker.  
	dbUserName: [async ({ }, use) => {  
		// Use workerIndex as a unique identifier for each worker.  
		const userName = `user-${test.info().workerIndex}`;  
		// Initialize user in the database.  
		await createUserInTestDatabase(userName);  
		await use(userName);  
		// Clean up after the tests are done.  
		await deleteUserFromTestDatabase(userName);  
	}, { scope: 'worker' }],  
});
```

Then test should import test from the fixture.

```ts 
// tests/example.spec.ts

// Important: import our fixtures.  
import { test, expect } from '../playwright/fixtures';  

test('test', async ({ dbUserName }) => {  
	// Use the user name in the test.  
});
```