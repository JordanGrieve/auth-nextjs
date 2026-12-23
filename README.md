# auth-nextjs

Email and password sign-in for Next.js, written by hand to learn how it works: sign-up,
email verification, sign-in and pages only signed-in users can open.

**Status:** a learning project, not finished. Use a maintained auth library for anything
real.

## How it works

1. **Sign up.** The password is hashed with bcrypt and saved in MongoDB, and a verification
   link that lasts an hour is emailed.
2. **Verify.** Opening the link while signed out marks the account as verified.
3. **Sign in.** The server sets a signed token in an HTTP-only cookie that lasts a day.
4. **Protected pages.** `src/middleware.ts` sends visitors with no cookie to `/login`.

## What's missing

- `npm run build` fails on a type error in `src/app/profile/page.tsx`. `npm run dev` works.
- You can sign in without verifying your email. Once you have, the link takes you to your
  profile and doesn't verify the account.
- The sign-up, sign-in and log-out messages never show, so a wrong password looks like nothing
  happened. Only the verification page says whether it worked.
- The page check only looks for a cookie called `token`. It doesn't check that the token is
  valid.
- There's no password reset page. Only the email code for it exists.
- The home page is still the Next.js starter page.

## Tech stack

Next.js 16, React 19, TypeScript, MongoDB with Mongoose, `jsonwebtoken`, `bcryptjs`,
Nodemailer and Tailwind CSS 4.

## Run it

You need a MongoDB database and a free [Mailtrap](https://mailtrap.io) sandbox inbox, which
catches the emails.

```bash
npm install
```

Create `.env`:

```bash
MONGO_URL=mongodb://localhost:27017/auth
TOKEN_SECRET=any_long_random_string
NODEMAILER_USERNAME=your_mailtrap_username
NODEMAILER_PASSWORD=your_mailtrap_password
domain=http://localhost:3000
```

Then start it and open http://localhost:3000/signup:

```bash
npm run dev
```
