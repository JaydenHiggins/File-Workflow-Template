# Express.js Development Patterns

## Middleware Chain

### Order Matters
Middleware executes in the order it is registered. A typical order:
1. Security headers (helmet)
2. CORS
3. Request parsing (express.json, express.urlencoded)
4. Logging (morgan)
5. Authentication
6. Route handlers
7. 404 handler
8. Error handler (MUST be last)

### Error Middleware Signature
Express identifies error handlers by their 4-parameter signature. ALL four parameters must be present:
```ts
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  console.error(err.stack);
  res.status(500).json({ error: "Internal server error" });
});
```
If you omit `next`, Express treats it as a regular middleware and skips it for errors.

## Router Organization

### Modular Routers
Split routes by resource/feature:
```ts
// routes/users.ts
const router = Router();
router.get("/", listUsers);
router.get("/:id", getUser);
router.post("/", createUser);
export default router;

// app.ts
app.use("/api/users", usersRouter);
app.use("/api/orders", ordersRouter);
```

### Route Prefixing
Use `Router({ mergeParams: true })` when nesting routers that need parent route params:
```ts
// /api/users/:userId/orders
const ordersRouter = Router({ mergeParams: true });
ordersRouter.get("/", (req, res) => {
  const { userId } = req.params; // Available from parent
});
usersRouter.use("/:userId/orders", ordersRouter);
```

## TypeScript Integration

### Typing Request and Response
```ts
interface CreateUserBody {
  email: string;
  name: string;
}

router.post("/", async (req: Request<{}, {}, CreateUserBody>, res: Response) => {
  const { email, name } = req.body; // Typed
});
```
Generic params: `Request<Params, ResBody, ReqBody, Query>`.

### Custom Request Properties
Extend the Express namespace for properties added by middleware (auth user, request ID):
```ts
declare global {
  namespace Express {
    interface Request {
      user?: User;
      requestId: string;
    }
  }
}
```
Place in a `types/express.d.ts` file included in your tsconfig.

### Runtime Validation
TypeScript types vanish at runtime. Use Zod for request validation:
```ts
const CreateUserSchema = z.object({ email: z.string().email(), name: z.string().min(1) });

router.post("/", (req, res, next) => {
  const result = CreateUserSchema.safeParse(req.body);
  if (!result.success) return res.status(400).json({ errors: result.error.flatten() });
  // result.data is fully typed
});
```

## Error Handling

### Centralized Error Handler
Define custom error classes and handle them in one place:
```ts
class AppError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message);
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(404, `${resource} not found`);
  }
}

// Error handler middleware
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({ error: err.message });
  }
  console.error(err);
  res.status(500).json({ error: "Internal server error" });
});
```

### Async Wrapper Pattern
Express does not catch promise rejections automatically (fixed in Express 5). For Express 4:
```ts
const asyncHandler = (fn: RequestHandler): RequestHandler =>
  (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

router.get("/users/:id", asyncHandler(async (req, res) => {
  const user = await db.user.findUnique({ where: { id: req.params.id } });
  if (!user) throw new NotFoundError("User");
  res.json(user);
}));
```
In Express 5, async errors are caught natively and this wrapper is unnecessary.

## Authentication

### JWT Middleware
```ts
function authenticate(req: Request, res: Response, next: NextFunction) {
  const header = req.headers.authorization;
  if (!header?.startsWith("Bearer ")) return res.status(401).json({ error: "No token" });
  try {
    const payload = jwt.verify(header.slice(7), JWT_SECRET) as JwtPayload;
    req.user = payload;
    next();
  } catch {
    res.status(401).json({ error: "Invalid token" });
  }
}

// Apply to specific routes
router.get("/profile", authenticate, getProfile);
// Or to all routes in a router
protectedRouter.use(authenticate);
```

### Passport.js
Use strategies for OAuth (Google, GitHub). For simple JWT auth, raw middleware is often simpler than Passport.

## Project Structure

```
src/
  app.ts               # Express app setup, middleware
  server.ts            # HTTP server, port binding
  config.ts            # Environment config
  routes/
    index.ts           # Main router combining all sub-routers
    users.ts
    orders.ts
  middleware/
    auth.ts
    validate.ts
    errorHandler.ts
  services/
    userService.ts     # Business logic
  models/              # Database models (Prisma/TypeORM/Drizzle)
  types/
    express.d.ts       # Request extensions
```

## Common Mistakes

1. **Not handling async errors (Express 4)**: Unhandled promise rejections crash the process. Use the asyncHandler wrapper or migrate to Express 5.
2. **Middleware order bugs**: Placing the error handler before routes, or auth after the routes it should protect.
3. **Sending responses twice**: Check for early returns. Calling `res.json()` twice throws "headers already sent."
4. **Not validating input**: TypeScript types do not exist at runtime. Always validate req.body, req.params, and req.query.
5. **Blocking the event loop**: CPU-heavy work (image processing, large JSON parsing) blocks all requests. Use worker threads or a job queue.
6. **Hardcoded CORS origins**: Use environment variables for allowed origins. Do not use `cors({ origin: "*" })` in production.
