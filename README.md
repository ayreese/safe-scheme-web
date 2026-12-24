# Safe Scheme (web)

The front end for Safe Scheme, a task manager for projects, tasks and subtasks.
The serverless backend is in [safe-scheme-api](https://github.com/ayreese/safe-scheme-api)
(AWS SAM, Lambda, API Gateway, DynamoDB and Cognito).

**Status:** in progress. The landing page and the sign-up, email confirmation and login screens are built.
The task manager screens are not in this repo yet.

## Built with

- Next.js (App Router), React and TypeScript
- Tailwind CSS
- Amazon Cognito, through the AWS SDK
- React Hook Form
- Swiper

## Run locally

```bash
git clone https://github.com/ayreese/safe-scheme-web.git
cd safe-scheme-web
pnpm install
```

Create a `.env.local` file with your Cognito app client ID:

```
NEXT_PUBLIC_CLIENTID=your_cognito_app_client_id
```

Then run `pnpm dev` and open http://localhost:3000.
