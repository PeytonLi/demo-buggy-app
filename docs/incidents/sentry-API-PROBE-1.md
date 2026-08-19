## VoiceSRE Autonomous Fix
**Incident:** TypeError: Cannot read properties of undefined (reading id) (SENTRY, production)
**Root cause:** The function in user.ts does not check if the user exists before accessing its 'id' property, leading to a TypeError when the user is not found.
**Explanation:** Added a null check for the user object. If the user is not found, the function now throws an explicit error, which can be caught by the API handler to return a proper 404 response. This prevents the TypeError and preserves the contract that the caller receives a valid user object or an error.

```diff
--- a/app/lib/user.ts
+++ b/app/lib/user.ts
@@ -0,0 +1,9 @@
+import { prisma } from './db';
+
+export async function getUserById(id: string) {
+  const user = await prisma.user.findUnique({ where: { id } });
+  if (!user) {
+    throw new Error('User not found');
+  }
+  return user;
+}
```