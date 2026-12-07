# Contributing to ShowUp

Thank you for your interest in contributing to **ShowUp**!

## Local Development Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your values:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_LINKEDIN_CLIENT_ID`

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Build & verify before opening a PR:**
   ```bash
   npm run build
   ```

## Pull Request Guidelines

- Keep changes focused and well-scoped.
- Ensure `npm run build` succeeds without TypeScript or Vite errors.
- Do not commit `.env` files or API secrets.
