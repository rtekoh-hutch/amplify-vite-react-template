# Deployment runbook: amplify-vite-react-template

Status of this document: written from the AWS docs and the failed builds seen so far. Steps marked **[UNVERIFIED]** have not been run end to end. The first successful deployment should confirm or correct them, and this file should be updated afterwards.

## 1. How the pieces fit together

| Piece | What it is | Where it deploys |
| --- | --- | --- |
| Frontend | React + Vite app in `src/` | New AWS Amplify (the `aws amplifygen3` service), configured by `amplify.jsonc` |
| Backend | Amplify Gen 2 backend in `amplify/` (Cognito auth, AppSync + DynamoDB `Todo` model) | CloudFormation, deployed by `npx ampx pipeline-deploy` |
| Link between them | `amplify_outputs.json`, which `src/main.tsx` imports | Generated at build time by `npx ampx generate outputs` |

Facts that cause most failures:

- `amplify_outputs.json` is in `.gitignore`. It is never in the repo, so every build must generate it. Without it, `tsc` fails with `TS2307: Cannot find module '../amplify_outputs.json'`.
- The new Amplify ignores `amplify.yml`. It reads `amplify.jsonc`.
- The new Amplify does not deploy a Gen 2 backend. You deploy the backend yourself, first.
- The Gen 2 app ID looks like `d1234abcd`. It is not the app name.
- Environment variables are not stored in `amplify.jsonc`. They are set on the environment with the CLI or the console.

Source: [Deploy with an Amplify Gen 2 backend](https://docs.aws.amazon.com/amplify/latest/userguide/build-with-amplifygen3-amplify-gen2-backend.html).

## 2. Prerequisites

1. An AWS account and an IAM identity that can create CloudFormation stacks, IAM roles, Cognito, AppSync and DynamoDB resources (for `ampx pipeline-deploy`), and that can use `aws amplifygen3`.
2. Node.js 20.20 or later and npm 10.8 or later (from `engines` in `package.json`). Check with `node -v` and `npm -v`.
3. A recent AWS CLI v2 that includes the `amplifygen3` command. Check with `aws amplifygen3 help`. If it prints `Found invalid choice 'amplifygen3'`, upgrade the CLI (see section 8).
4. Git access to the repository.
5. The AWS account and Region are bootstrapped for the CDK (Gen 2 backends need it). **[UNVERIFIED for this account]** Run once per account and Region:
   ```bash
   npx cdk bootstrap aws://<ACCOUNT_ID>/<REGION>
   ```

Pick one Region and use it for everything below. Set it once:

```bash
export AWS_REGION=us-west-2      # replace with your Region
aws sts get-caller-identity       # confirm the account is the one you intend to use
```

## 3. One-time setup

### 3.1 Find or create the Gen 2 app ID

List existing Gen 2 (classic Amplify Hosting) apps:

```bash
aws amplify list-apps --region $AWS_REGION --query "apps[].{name:name,appId:appId}" --output table
```

If your app is not listed, check every Region:

```bash
for r in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do echo "== $r"; aws amplify list-apps --region $r --query "apps[].[name,appId]" --output text; done
```

If no app exists, create one and a `main` branch. **[UNVERIFIED]** This is the standard `aws amplify` API, but it has not been confirmed to work with `pipeline-deploy` and `generate outputs` for this repo:

```bash
aws amplify create-app --name amplify-vite-react-template --region $AWS_REGION --query "app.appId" --output text
aws amplify create-branch --app-id <APP_ID> --branch-name main --region $AWS_REGION
```

Write the `appId` down. Below it is called `<GEN2_APP_ID>`.

### 3.2 Deploy the backend

From the repo root:

```bash
npm ci
npx ampx pipeline-deploy --app-id <GEN2_APP_ID> --branch main
```

Wait for it to finish with exit code 0. Then confirm the outputs can be generated locally:

```bash
npx ampx generate outputs --app-id <GEN2_APP_ID> --branch main
ls amplify_outputs.json
```

If this works locally, the deploy steps below will work in the build too, apart from permissions (section 7).

### 3.3 Create the new Amplify app and environments

If the app does not exist in the new Amplify yet, run from the repo root:

```bash
aws amplifygen3 create
```

This writes `amplify.jsonc`. Do not add a `backend` block to it. A `backend` block makes the new Amplify create its own database and auth, which this app does not use.

### 3.4 Set the environment variables

Do not hardcode the app ID in `amplify.jsonc`. Set it as a variable on each environment:

```bash
aws amplifygen3 var set AMPLIFY_APP_ID <GEN2_APP_ID> --env production
aws amplifygen3 var set AMPLIFY_BRANCH main --env production
```

Repeat with `--env preview` if you use previews.

### 3.5 Check `amplify.jsonc`

It must look like this. The build command must use the two variables:

```jsonc
{
  "name": "amplify-vite-react-template",
  "deploy": {
    "install": "npm ci",
    "build": "npx ampx generate outputs --app-id $AMPLIFY_APP_ID --branch $AMPLIFY_BRANCH && npm run build",
    "output_directory": "dist"
  },
  "env": { "production": {}, "preview": {} }
}
```

**Known problem in the current repo:** the committed file has `--app-id amplify-vite-react-template --branch main` hardcoded. That value is the app name, not a Gen 2 app ID. Replace it with the variables above.

## 4. Deploy

Choose one.

**A. From Git (normal path).** Commit and push to `main`. The new Amplify builds and deploys it.

```bash
git add amplify.jsonc
git commit -m "Update build config"
git push origin main
```

**B. From the CLI.** Run from the repo root. Do not use `--prebuilt`, because that skips the service-side build and `generate outputs` would never run:

```bash
aws amplifygen3 deploy --env production
```

Order rule: always run `ampx pipeline-deploy` and wait for it to succeed before the frontend deploy. If the backend changed, deploy it first.

## 5. Verify

1. In the Amplify console, open the deployment. The **Build** phase must show **Succeeded**.
2. In the build log, confirm these lines appear, in this order: `npm ci`, `npx ampx generate outputs ...`, `npm run build`, then `vite build`.
3. Open the deployment URL. The page shows "My todos". Click **+ new**, enter text, and confirm the item appears in the list.

## 6. Day-to-day changes

| Change | What to do |
| --- | --- |
| Frontend only (`src/`) | Push to `main`. |
| Backend (`amplify/`) | Run `npx ampx pipeline-deploy --app-id <GEN2_APP_ID> --branch main` first, then push or run `aws amplifygen3 deploy`. |
| New environment | Add `env.<name>` in `amplify.jsonc`, then set `AMPLIFY_APP_ID` and `AMPLIFY_BRANCH` for it. Use a separate Gen 2 branch per environment. |

## 7. Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `TS2307: Cannot find module '../amplify_outputs.json'` | The build did not generate the file. `amplify.yml` is ignored by the new Amplify. | Use `amplify.jsonc` as in section 3.5. |
| `ERR_MODULE_NOT_FOUND` from `npx ampx generate outputs`, Node v24 | A package that `ampx` imports is missing in the build's `node_modules`. **Open issue. Cause not yet identified.** | Open **View logs**, search for `Cannot find package`, and record the package name here. Then check `npm ls <package>` locally and compare Node versions (local vs the build's Node 24). |
| `generate outputs` fails with an access or "stack not found" error | Wrong app ID or branch, backend not deployed yet, or the environment's IAM role cannot read the backend deployment. | Check the variables with `aws amplifygen3 var list --env production`. Rerun section 3.2. Grant the environment's IAM role read access to the backend deployment for that app and branch. |
| `aws: Found invalid choice 'amplifygen3'` | The AWS CLI is too old, which includes the default CloudShell version. | Upgrade the CLI (section 8). |
| `aws amplify list-apps` returns nothing | No classic or Gen 2 app in that Region. The new Amplify app is not listed by this command. | Try other Regions (section 3.1) or create the app. |
| Backend deploy fails on bootstrap | Account and Region are not CDK-bootstrapped. | Run the `cdk bootstrap` command in section 2. |

## 8. Upgrading the AWS CLI in CloudShell

```bash
curl -s "https://awscli.amazonaws.com/awscli-exe-linux-$(uname -m).zip" -o awscliv2.zip
unzip -q awscliv2.zip
./aws/install -i ~/.local/aws-cli -b ~/.local/bin --update
export PATH=~/.local/bin:$PATH
hash -r
aws --version
```

## 9. Rollback and teardown

- **Roll back the frontend:** `aws amplifygen3 rollback` (see `aws amplifygen3 rollback help` for options).
- **Delete the new Amplify app:** `aws amplifygen3 app delete --app amplify-vite-react-template --region $AWS_REGION`. This is permanent. It deletes all environments, deployments, databases and auth users in the new Amplify, with no snapshot. It does not delete the Gen 2 backend.
- **Delete the Gen 2 backend:** delete the app with `aws amplify delete-app --app-id <GEN2_APP_ID>`, and delete the backend's CloudFormation stacks (their names start with `amplify-<GEN2_APP_ID>-`). This deletes the Cognito user pool and the DynamoDB table with its data.
