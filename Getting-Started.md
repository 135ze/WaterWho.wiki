# Code structure
We are using the T3 stack! For Next.js apps with type safety.

# Front-end
React tsx pages with Bootstrap styling
- `~/src/app` for pages
- `~/src/styles` for global css

# Back-end
- tRPC endpoints
- Prisma for db schema
- `~/prisma`

# Middle-ware
- Clerk authentication
- `~/src/app/middleware.tsx`
- Also used for user accounts 😀 more info below

# Other folders
- Everything is within the one repo! So when hovering over an api endpoint in the front-end, you can easily see the exact types and names it requires, and can easily ctrl+click to view the implementation. Everything is run with one npm run dev too 🤯

# Running the app
- `git clone https://github.com/135ze/waterwho`
- `cd` into that directory (whatever/WaterWho)
- `git pull` just in case! If you want to be even safer you can git fetch, then git pull 😸
- `npm i` (download all da node modules for ur packages)
- Get the `.env` file from ansh (see the chat for the kitchen) , and rename it to .env instead of just env. Place it in the root directory (same dir as `.gitignore`. It’s being git ignored bc we have super secret info in there so be careful!)
- npm run dev to run!
- Sometimes if the page freezes while in dev mode, do ctrl + c to force it to compile or something. Blame ansh for setting up some auth or something idk

# Creating pages
The names of the routes are the same as the name of the folder. So from today, the whatever folder was created with an exact copy of the page.tsx in our home page, so then localhost:3000/whatever renders the html from that page.tsx.

IMPORTANT: MAKE SURE 'use client' IS AT THE TOP OF EACH PAGE because of client-side rendering 👍
Just copy the other page.tsx files’ set-up
The default function should have a different name as good style but it’s not necessary (as demonstrated by ansh renaming Home to whatever and nothing breaking)

ALSO IMPORTANT (but not bold-worthy important): when importing api, make sure it’s ~/trpc/react bc it has hurt ansh before 😢

MORE IMPORTANT: use square brackets for the folder name (like [id]) for the behaviour of routes that aren’t defined, so we can follow the same format for user profiles and stuff

# Routing Syntax
See docs lol: https://nextjs.org/docs  
(but make sure it’s under “Using App Router)

# API Endpoints
We are using trpc POSTs!

# Getting data
const filleruser = api.post.getUserPic.useQuery({userRequested: params.id})

We are importing api (with the from "~/trpc/react";!), so api.post.[name of thing].useQuery([data]).data for the data (even tho he didn’t do it for this one… strange)

# Mutating data
See https://trpc.io/docs/v9/react-mutations I guess

# Clerk data
Clerk has a built-in login component, so we can use their stuff for our user profiles (full name, emails, phone numbers, discord pfps, etc.)
import { SignIn,  useUser } from "@clerk/nextjs";

const user = useUser();
Do user. for all the options, can access a lot of stuff in there 😎 like successful auth and also all their infos mentioned above
