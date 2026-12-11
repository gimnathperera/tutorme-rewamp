# TutorMe Revamp

Next.js 14 + TypeScript web app for TutorMe.

## Getting Started

```bash
pnpm install
pnpm dev
```

App runs on [http://localhost:4000](http://localhost:4000).

## Scripts

- `pnpm dev` – start local development server.
- `pnpm build` – production build.
- `pnpm start` – run production build.
- `pnpm lint` – run Next.js ESLint checks.

## Project Structure

```text
src/
├── app/                    # Next.js app router pages and API routes
├── components/
│   ├── form-controls/      # Reusable form-centric components (city, district, multi-select)
│   ├── upload/             # File upload dropzones (single and multi)
│   ├── home-page/          # Homepage sections
│   ├── shared/             # Shared UI blocks
│   └── ui/                 # Primitive UI components
├── configs/                # Static config/constants/json
├── contexts/               # React contexts
├── hooks/                  # Reusable hooks
├── lib/                    # Helpers and static data
├── store/                  # Redux toolkit store and API slices
├── types/                  # TS contracts
└── utils/                  # Utility helpers
```

## Notes on Restructure

- Core form and upload components are now grouped by domain under `src/components/form-controls` and `src/components/upload`.
- Backward-compatible re-export files remain in original paths to avoid breaking existing imports.

## Deployment

Needs Docker Desktop running and the Azure CLI signed in (`az login`). Build from an up-to-date `main`.

`NEXT_PUBLIC_*` values are fixed into the app at build time, so your `.env` must have all of them with the live values. This lists what the web app uses:

```powershell
az webapp config appsettings list -n tutorme-web-frontend -g (az webapp list --query "[?name=='tutorme-web-frontend'].resourceGroup" -o tsv) --query "[?starts_with(name,'NEXT_PUBLIC_')].{name:name, value:value}" -o table
```

Sign in to the registry:

```powershell
az acr login --name tutormebackend
```

Check the last released version, then use the next one in place of `2.3.0` below:

```powershell
az acr repository show-tags --name tutormebackend --repository tutorme-client --orderby time_desc --top 5 -o table
```

Build with both tags (from the project root):

```powershell
docker build -t tutormebackend.azurecr.io/tutorme-client:latest -t tutormebackend.azurecr.io/tutorme-client:2.3.0 .
```

If the build succeeds, push the version tag:

```powershell
docker push tutormebackend.azurecr.io/tutorme-client:2.3.0
```

Push `latest`:

```powershell
docker push tutormebackend.azurecr.io/tutorme-client:latest
```

Pushing does not deploy. To release, open the `tutorme-web-frontend` web app in Azure, go to **Deployment Center**, set the main container tag to the new version and save. To roll back, set the previous version.
