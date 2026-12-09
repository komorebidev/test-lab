# Setting up Test Lab (sign-in, Key Vault, GitHub)

Same approach as Tango's setup, except it's **invite only** (just the emails in `-AllowedEmails`) and has **its own External ID tenant**, so its users stay apart from Tango's.

> [!WARNING]
> **Future work (as in Tango):** sign-in has no client secret yet. To add one: create it on the `Test Lab` app registration, then `./setup-testlab.ps1 -UseClientSecret`.

You need: about 45 minutes (the new tenant can take up to 30 to create), the Entra admin center, and PowerShell (Azure Cloud Shell or a Codespace with `pwsh`).

## First time: the order matters

1. Tenant and app registration (step 1)
2. `setup-testlab.ps1` (step 2, with the token from step 3)
3. `setup-github.ps1`, then the environment and four secrets on GitHub by hand (step 4): **make the repo public first**
4. **Deploy the code** (Actions → **Test Lab · deploy app**), then `az webapp start …` if the site was stopped

> [!IMPORTANT]
> **The web app starts empty.** Until the code is deployed (the last step above), it fails to start (*exit code 3*) over and over, and Azure eventually stops it. That's expected, not a bug: finish the GitHub setup and deploy.

## Quick reference (after the first setup)

Run from `bicep`, signed in to your **normal** Azure account. The script remembers everything from the last run, so pass only what changes. It is always safe to re-run.

| I want to… | Do |
|---|---|
| Build the lab | Open the page → **Build lab** (5–10 minutes) |
| My IP changed | Open the page from the new place → **Allow my IP** |
| Delete the lab now (instead of 19:00) | Page → Power → **Delete lab now** → **Yes, delete the lab** |
| Add or remove someone | `./setup-testlab.ps1 -AllowedEmails "me@…,colleague@…"` (the full list: it replaces the old one) |
| Make a new VM password | `./setup-testlab.ps1 -NewVmPassword` (applies to the next lab you build) |
| Replace the GitHub token (it expired) | `./setup-testlab.ps1 -GitHubToken "github_pat_…"` |
| Build the lab every weekday morning | Set the repo variable `TESTLAB_CLIENT_IP`, then uncomment `schedule` in `.github/workflows/testlab-build.yml` |
| Watch the live logs | `./tail.ps1` (turn on app logs once: see *Problems* below) |
| Check the setup | `https://labapp-<suffix>.azurewebsites.net/api/health` |
| See what sign-in sends | `https://labapp-<suffix>.azurewebsites.net/api/health/whoami` while signed in |
| Redeploy the Azure setup without changes | `./setup-testlab.ps1` |

## Handy commands

Replace `<suffix>` (e.g. `d3c0`). All from Cloud Shell, normal directory.

| To… | Run |
|---|---|
| Start the site (Azure stops it after repeated start failures) | `az webapp start --name labapp-<suffix> --resource-group vmpanel-<suffix>` |
| Restart it | `az webapp restart --name labapp-<suffix> --resource-group vmpanel-<suffix>` |
| Is it running, or over the Free quota? | `az webapp show -g vmpanel-<suffix> -n labapp-<suffix> --query "{state:state, usage:usageState}" -o table` (`Exceeded` = quota) |
| Paid B1 for now / back to Free | `az appservice plan update --name testlab-plan-<suffix> --resource-group vmpanel-<suffix> --sku B1` (or `--sku F1`) |
| Turn on app logs (once), then watch | `az webapp log config --name labapp-<suffix> --resource-group vmpanel-<suffix> --docker-container-logging filesystem`, then `./tail.ps1` |
| Download all logs | `az webapp log download --name labapp-<suffix> --resource-group vmpanel-<suffix> --log-file logs.zip` (newest `*_default_docker.log`) |
| See the sign-in settings the app uses | `az webapp auth microsoft show --name labapp-<suffix> --resource-group vmpanel-<suffix> --query registration -o json` |
| Read a saved value | `az keyvault secret show --vault-name testlabkv-<suffix> --name auth-client-id --query value -o tsv` (or `auth-issuer`, `vm-admin-username`) |
| Lab VM size now | `az vm show -g testlab-<suffix> -n labvm-<suffix> --query hardwareProfile.vmSize -o tsv` |

## 1. Sign-in: Test Lab's own External ID tenant

At <https://entra.microsoft.com>. Write down the **tenant ID**, **domain**, **client ID** and **issuer URL** as you go.

1. **Create the tenant** (in your normal directory): **Entra ID** → **Overview** → **Manage tenants** → **+ Create** → **External**.
   - Name `Test Lab Users`, domain e.g. `testlabusers` (must be unique worldwide), location **Japan**.
   - **Subscription** tab: your subscription, resource group **Create new** → `vmpanel-<suffix>` in **Japan East**. It must be a group that's never deleted: the tenant's link blocks its group from being deleted, which would break the nightly cleanup. The setup script expects Japan East.
   - **Create**. It can take up to 30 minutes.
2. **Switch into it** (gear icon → **Directories + subscriptions** → **Switch**). Copy the **Tenant ID** from **Entra ID** → **Overview**.
3. **App registrations** → **+ New registration**: name `Test Lab`, **single tenant**, Redirect URI type **Web**: `https://labapp-<suffix>.azurewebsites.net/.auth/login/aad/callback`. Copy the **Application (client) ID**.
4. **Authentication** → *Implicit grant and hybrid flows* → tick **ID tokens (used for implicit and hybrid flows)** → **Save**. **Easy to miss, and sign-in can't work without it:** you get the email code, then a 401 or a white page at `/.auth/login/aad/callback`.
5. **Token configuration** → **+ Add optional claim** → **ID** → **email** → tick *Turn on the Microsoft Graph email, profile permission* → **Add**. In **API permissions**, click **Grant admin consent** if the button is there.
6. **User flows** → **+ New user flow**: name `signin-email`, identity provider **Email one-time passcode**, attribute **Email Address** → **Create**. Then open it → **Applications** → **+ Add application** → **Test Lab**. Don't skip this: without it the sign-in page says the account doesn't exist and its "create account" link is broken.
7. **Issuer URL:** `https://<domain>.ciamlogin.com/<tenant ID>/v2.0`. Tenant ID and domain (before `.onmicrosoft.com`) are on **Entra ID** → **Overview**. Or: **Test Lab** app → **Overview** → **Endpoints** → copy *OpenID Connect metadata document* and delete `/.well-known/openid-configuration` from the end. Check it: the full metadata address opens as text starting with `{`.

Anyone can make an account in the tenant through that flow, but the page only lets in the emails on your list.

## 2. Run the setup script

Switch back to your **normal** directory. In Cloud Shell (PowerShell):

```powershell
gh repo clone komorebidev/test-lab   # or: cd test-lab; git pull
cd test-lab/bicep
az account show --output table     # the subscription ID must end in your <suffix>
./setup-testlab.ps1 `
    -AllowedEmails "you@example.com" `
    -ClientId "<Application (client) ID>" `
    -Issuer "https://<domain>.ciamlogin.com/<tenant ID>/v2.0"
```

If the old `testlabapp-<suffix>` resource group still exists, delete it first (`az group delete --name testlabapp-<suffix>`): the web app keeps its name `labapp-<suffix>`, which can only exist once. The new home is `vmpanel-<suffix>`, which the nightly cleanup doesn't touch.

- **Emails:** one string, separated by commas (`"you@example.com,colleague@example.com"`). Each run replaces the whole list.
- **GitHub token** (step 3): don't put it in the command. The script asks for it; paste it there (nothing shows while pasting) and press **Enter**. Enter alone skips it.
- **Client ID and issuer** are saved in Key Vault, so later runs need neither.

It deploys `main.bicep`, saves the secrets to Key Vault (VM username `auser`, a new random VM password, the GitHub token, the sign-in values) and restarts the app. It never prints a secret. If it fails it says so in red; fix it and run it again.

## 3. GitHub token for the Build lab button

The Build lab button needs a token that can only run this repo's workflows:

1. GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Name `testlab-build`. Expiration: the longest offered (put the date in your calendar).
3. **Repository access** → **Only select repositories** → `komorebidev/test-lab`.
4. **Repository permissions** → **Actions**: **Read and write**. Nothing else.
5. **Generate**, copy it, and paste it when `setup-testlab.ps1` asks (or `./setup-testlab.ps1 -GitHubToken "github_pat_…"`). It goes straight into Key Vault.

## 4. Let GitHub deploy and build (once)

From the repo root, signed in with `az login`:

```powershell
cd ..
./setup-github.ps1
```

It creates two password-less sign-ins for GitHub:

| Sign-in | Allowed to | Trusted for |
|---|---|---|
| `github-deploy` (shared with Tango) | Deploy web apps | This repo's `main` branch |
| `github-testlab-builder` | Contributor on the subscription (it creates `testlab-<suffix>`) | Only jobs using the GitHub environment `testlab`, which only runs from `main` |

Then it tries to finish the GitHub side. **Doing that by hand is normal** (it's what we did): the script prints the values, and `gh` usually isn't allowed to save them.

**On GitHub, by hand** (komorebidev/test-lab → **Settings**):

1. **Environments** → **New environment** → `testlab` → *Deployment branches and tags*: **Selected branches and tags** → add rule `main`. Needed for safety, not to make it run: GitHub creates `testlab` by itself on the first build, but without the `main` rule, so any branch could use the builder's subscription access.
2. **Secrets and variables** → **Actions** → **New repository secret**, four times, with the values the script printed (IDs, not passwords):
   `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `TESTLAB_BUILDER_CLIENT_ID`. Repository secrets, not environment secrets.

(For the script to do this itself, sign `gh` in through the browser with `gh auth login`. Don't give the Build lab token more access: the web page uses it.)

Then put the code on the app and start it:

1. **Actions** → **Test Lab · deploy app** → **Run workflow**
2. `az webapp start --name labapp-<suffix> --resource-group vmpanel-<suffix>` (if Azure stopped it while it was empty)

No GitHub yet? `cd app; python zip.py; cd ..; ./deploy.ps1` does the same by hand.

## 5. Check it

1. `https://labapp-<suffix>.azurewebsites.net/api/health`: you want `sign_in`, `vm_password_from_key_vault` and `build_button` to be `true`, and `allowed_emails` above 0. Key Vault values can take a few minutes after the first run; restart the app if they stay `false`.
2. Open the page → **Sign in with email** → the code from your mail. The first time, you create your account in the tenant (email → code); after that it's just sign-in.
3. **Build lab**. The page shows the build and refreshes itself. When it's done, copy the IP and password into Remote Desktop.
4. *Not invited*? Open `/api/health/whoami`. If `email` is empty, check step 1.3.

## Problems we hit and how they were fixed

| What happened | Why | Fix |
|---|---|---|
| VM password typed by hand on every deploy (`${today}Pass!`) | `main.bicep` built the lab and the app together, with the password as a parameter | The password lives in Key Vault; `lab.bicep` reads it itself |
| The web page and its settings disappeared every night | Lab Cleanup deletes every resource group with `lab` in its name (`*lab*`), and the app was in `testlabapp-<suffix>` | The app moved to `vmpanel-<suffix>` (no `lab`, no `test`). Delete the old group before the first run |
| The web page lost its permission every night | The role was given on `testlab-<suffix>`, which the cleanup deletes | The role is given on the subscription; it only allows reading VMs and starting/stopping them |
| Remote Desktop blocked after deploying from a Codespace | The IP lookup returned the Codespace's IP, not the PC's | The page uses the IP your browser connects from (**Build lab** / **Allow my IP**) |
| Actions: *Login failed … Not all values are present. Ensure 'client-id' and 'tenant-id' are supplied* | The repo secrets don't exist yet (GitHub passes empty values) | Add the four repository secrets (step 4), then re-run the workflow |
| Sign-in page: *このアカウントはこの組織には存在しません* (account doesn't exist) with a raw `<aadSelfSignup>` tag instead of a link | The Test Lab app isn't attached to a sign-up user flow, and the tenant is new and empty | Step 1.6: add **Test Lab** to `signin-email` → **Applications**, wait a minute, retry in a private window |
| Not sure which resource group to link the new tenant to | The tenant creation asks for one | `vmpanel-<suffix>`, Japan East (never one with `lab` in it: see step 1.1) |
| Email code works, then **401** or a **white page** at `/.auth/login/aad/callback`, and `/api/health/whoami` says `signed_in: false` | **ID tokens** was not ticked on the app registration, so Microsoft sent no token (the real cause) | Step 1.4: tick **ID tokens** → **Save**, retry in a new window |
| Same 401, and `az webapp auth microsoft show … -o json` shows `"…3446\n"` | The client ID was saved with a line break from copy-paste | `./setup-testlab.ps1 -ClientId "…"` again (the script now trims pasted values) |
| Still 401 after both | Admin consent missing, or another app registration setting | **API permissions** → **Grant admin consent**. Or F12 → Network → `callback` → **Payload**: `error_description` names the problem (`AADSTS…`) |
| Web app keeps failing: *Container exited with exit code 3*, then *Site … stopped* | The new web app has no code yet (GitHub setup not finished) | Finish step 4 and deploy the code (or `deploy.ps1`), then `az webapp start` |
| `tail.ps1` only shows Azure's messages, no Python errors | App logs are off by default | `az webapp log config --name labapp-<suffix> --resource-group vmpanel-<suffix> --docker-container-logging filesystem` |
| *403 Site Disabled* (also from `tail.ps1`) | The Free (F1) plan used its 60 CPU minutes for the day; sign-in, Key Vault and failed starts all use CPU | Wait for the daily reset, or switch to B1 and restart (*Handy commands*). `setup-testlab.ps1` puts it back to F1 |
| Pushed to main but no VM appeared | A push only deploys the page's code | Build the lab from the page (**Build lab**) or Actions → **Test Lab · build lab** |
| `setup-github.ps1`: *Resource not accessible by personal access token* | `gh` was signed in with a fine-grained token (e.g. the Build lab one), which can't manage environments or secrets | The Azure part is done. Add the environment and four secrets by hand (step 4) |
| Repo created private | Claude can only create private repos | Make it public before `setup-github.ps1` (environments need a public repo on GitHub Free) |
| Worried the build logs show IP addresses | The repo is public, so Actions logs are public | The workflow masks the IP and prints no outputs |
