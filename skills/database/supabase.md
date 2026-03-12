# Supabase Skills

## Architecture
- Supabase wraps PostgreSQL with auth, realtime, storage, and edge functions.
- Every project is a full Postgres instance -- you can use any PG feature, extension, or tool.
- Access via REST (PostgREST auto-generated), GraphQL (pg_graphql), or direct connection string.
- Dashboard provides SQL editor, table editor, and log explorer.

## Auth Patterns
- Email/password: `supabase.auth.signUp({ email, password })`, `signInWithPassword`.
- OAuth: `supabase.auth.signInWithOAuth({ provider: 'google' })` -- configure redirect URLs in dashboard.
- Magic link: `supabase.auth.signInWithOtp({ email })`.
- JWT is stored in local storage by default; access via `supabase.auth.getSession()`.
- Server-side: verify JWT in middleware. Use `supabase.auth.getUser()` (hits auth server) not `getSession()` (trusts local JWT).
- Auth helpers for Next.js: `@supabase/ssr` for cookie-based sessions.

## Row-Level Security (RLS)
- RLS is disabled by default on new tables -- this means ANYONE with the anon key can read/write. Enable immediately.
- Enable: `ALTER TABLE posts ENABLE ROW LEVEL SECURITY`.
- User owns row: `CREATE POLICY "Users can CRUD own posts" ON posts USING (auth.uid() = user_id)`.
- Role-based: `CREATE POLICY "Admins read all" ON posts FOR SELECT USING (auth.jwt()->>'role' = 'admin')`.
- Insert policy uses `WITH CHECK` (validates new data), select/update/delete use `USING` (filters existing rows).
- For update, use both: `USING (auth.uid() = user_id) WITH CHECK (auth.uid() = user_id)`.
- Test policies in SQL editor with `SET LOCAL role = 'authenticated'; SET LOCAL request.jwt.claims = '{"sub":"user-uuid"}'`.

## Realtime
- Subscribe to table changes: `supabase.channel('posts').on('postgres_changes', { event: '*', schema: 'public', table: 'posts' }, callback).subscribe()`.
- Filter: `filter: 'user_id=eq.some-uuid'` to limit events.
- Presence: track online users with `channel.track({ user_id, online_at })`.
- Broadcast: ephemeral messages between clients (no persistence).
- Realtime requires the table's replication enabled in dashboard (Database > Replication).

## Edge Functions
- Deno runtime, deployed globally. Write in TypeScript.
- Create: `supabase functions new my-function`, deploy: `supabase functions deploy my-function`.
- Access DB inside function: create a Supabase client with `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` env vars.
- Use service role key only server-side -- it bypasses RLS.
- Call from client: `supabase.functions.invoke('my-function', { body: { key: 'value' } })`.
- Good for: webhooks, third-party API calls, complex logic that should not run client-side.

## Client Usage (supabase-js)
- Query: `supabase.from('posts').select('id, title, author:users(name)').eq('published', true).order('created_at', { ascending: false }).range(0, 9)`.
- Insert: `supabase.from('posts').insert({ title, body, user_id }).select().single()`.
- Update: `supabase.from('posts').update({ title }).eq('id', postId).select().single()`.
- Delete: `supabase.from('posts').delete().eq('id', postId)`.
- Generate types: `supabase gen types typescript --project-id your-id > types/supabase.ts`.
- Use generated types: `const supabase = createClient<Database>(url, key)`.

## Storage
- Create buckets in dashboard or via API. Public buckets serve files without auth.
- Upload: `supabase.storage.from('avatars').upload(path, file, { contentType: 'image/png' })`.
- Signed URLs (private): `supabase.storage.from('docs').createSignedUrl(path, 3600)` (1 hour).
- Public URL: `supabase.storage.from('avatars').getPublicUrl(path)`.
- Access policies: similar to RLS. `CREATE POLICY ON storage.objects USING (bucket_id = 'avatars' AND auth.uid()::text = (storage.foldername(name))[1])`.
- Image transformations: append `?width=200&height=200` to public URLs (requires pro plan or self-hosted config).

## Common Mistakes
- Forgetting to enable RLS: the anon key is public, so without RLS anyone can read/write your tables.
- Not using generated types: leads to runtime errors from typos in column names and wrong assumptions about nullability.
- Using service role key client-side: this bypasses all RLS and gives full DB access.
- Over-querying with `select('*')` when you need specific columns.
- Not handling auth state changes: use `supabase.auth.onAuthStateChange()` to react to sign-in/out.
- Ignoring Postgres features: Supabase is Postgres, so use triggers, functions, and views instead of reimplementing logic in application code.
