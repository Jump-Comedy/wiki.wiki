## Download projects

```
cd ~
mkdir jump-dev
cd jump-dev
git clone https://github.com/Jump-Comedy/amplify.git
git clone https://github.com/Jump-Comedy/punchline-backend.git
git clone https://github.com/Jump-Comedy/punchline-frontend.git
git clone https://github.com/Jump-Comedy/internal-docs.git
```

## Fire Up Docker and dependencies

```
cd punchline-backend
docker-compose up
```

## Install NodeJS Ecommerce Services. Use Node 18 or greater
```
cd ~/jump-dev/punchline-backend
cp ~/jump-dev/internal-docs/env-vars/punchline-backend/.env .
```

To get around a bug in MedusaJS, temporarily remove these lines in `~/jump-dev/punchline-backend/medua-config.js`:

<img width="614" alt="image" src="https://github.com/user-attachments/assets/8a82d304-e606-4691-afcb-c74dfa21ec1a" />

```
npm i
npm run build
npm run migrate
npm run start
```

Revert the previous diff for `~/jump-dev/punchline-backend/medusa-config.js`

```
Ctrl+C # to kill the app
npm run build
npm run start
```

## Start Elixir app

```
cd ~/jump-dev/amplify
cp ~/jump-dev/internal-docs/env-vars/amplify/.env .
cp ~/jump-dev/internal-docs/env-vars/amplify/.env.test .
source .env
mix deps.get
mix ecto.migrate
iex -S mix phx.server
Mix.Tasks.Seed.Regions.run([])
```

## Start NextJS app
```
cd ~/jump-dev/punchline-frontend
cp ~/jump-dev/internal-docs/env-vars/punchline-frontend/.env.local .
npm i
npm run build
npm run dev
```

## Get Tests Running for Elixir App

To get tests running, we need to point to the test database, run migrations from both Node and Elixir, and apply some seeds.

`cd ~/jump-dev/punchline-backend`

Modify the DB port to 5436 in the .env file to point to DB (make sure to revert it after tests are setup)

`DATABASE_URL=postgres://postgres:postgres@localhost:5436/ticketmaester`

```
npm run build
npm run migrate
```

Now let's run migrations and tests in Elixir:

```
cd ~/jump-dev/amplify
source .env.test
mix ecto.migrate
iex -S mix phx.server
Mix.Tasks.Seed.Regions.run([])
Ctrl+C # to exit iex session
mix test
```

Visit http://localhost:3000 for the front page.

Visit http://localhost:3000/admin for the admin section. Make sure to create an account by clicking "Create Account" in the menu which you see when you visit the front page.



