## Test data isolation between parallel workers

1. Each worker gets its own user, created through a worker-scoped fixture named from `workerIndex`. Tests on the same worker reuse that user, so they must not change its data. A test that needs to change user data creates its own.
2. Create and delete test data through the API (`/services`).
3. Use direct DB access only for cleanup when the application has no suitable endpoint. Keep it in `/services` in a separate file, and name the missing endpoint in the fixture's name or in the commit message so the gap is visible.
4. Never create test data through the UI.
5. Import `test` and `expect` from `/fixtures`, never from `@playwright/test`.

```ts
// fixtures/index.ts
import { test as baseTest } from '@playwright/test';
import { env } from '../config/env';
import { UsersApi } from '../services/users.api';
import { deleteUserFromDatabase } from '../services/users.db';
import type { User } from '../types/user';

export { expect } from '@playwright/test';

export const test = baseTest.extend<{}, { workerUser: User }>({
  workerUser: [async ({ playwright }, use, workerInfo) => {
    const request = await playwright.request.newContext({ baseURL: env.apiBaseUrl });
    const usersApi = new UsersApi(request);
    const user = await usersApi.create(`user-${workerInfo.workerIndex}`);

    await use(user);

    await deleteUserFromDatabase(user.id);
    await request.dispose();
  }, { scope: 'worker' }],
});
```

```ts
// specs/example.spec.ts
import { test, expect } from '../fixtures';

test('User can see their profile', async ({ workerUser, profilePage }) => {
  await profilePage.open(workerUser.id);

  await expect(profilePage.userName).toHaveText(workerUser.name);
});
```