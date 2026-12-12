# Handover

For the next Claude Code session. Read this first, then [PROMPTS.md](PROMPTS.md) for what was asked and done so far.

## What this is

A Flask web page (`labapp-<suffix>`) that builds, starts, stops, connects to and deletes a Windows test VM on Azure. Sign-in is an emailed code (own Entra External ID tenant), invite-only. Secrets live in Key Vault. GitHub Actions does the deploying and building.

- Live page: `https://labapp-d3c0.azurewebsites.net/` (`<suffix>` = last 4 characters of the subscription ID, here `d3c0`)
- Repo: `komorebidev/test-lab` (private; must be made public for the GitHub environment rule on GitHub Free)
- Design: Overview layout in the Sand palette. Canvas: https://claude.ai/artifact/Srk4AUQbtJuVhcFhijb61U

## Two halves

| | Permanent | Disposable lab |
|---|---|---|
| Resource group | `vmpanel-<suffix>` | `testlab-<suffix>` |
| Contents | App Service plan `testlab-plan-<suffix>`, web app `labapp-<suffix>`, Key Vault `testlabkv-<suffix>`, custom role | Network, NSG rule `allow-rdp-client-ip`, VM `labvm-<suffix>`, auto-shutdown 18:30 JST |
| Bicep | `bicep/main.bicep` (run by `setup-testlab.ps1`) | `bicep/lab.bicep` (run by the build workflow) |

**Lab Cleanup deletes every resource group with "lab" in its name at 19:00 JST.** Nothing permanent may have "lab" in its group name. The External ID tenant must stay linked to `vmpanel-<suffix>` (Japan East).

## Layout

- `app/`: `app.py` (pages, Azure and GitHub calls), `auth.py` (sign-in gate, allow list), `templates/`, `static/testlab.css`, `zip.py`
- `bicep/`: templates, `setup-testlab.ps1`, `README.md` (how it fits together), `ACCOUNTS-SETUP.md` (step-by-step setup and every problem hit)
- `setup-github.ps1`: creates the two GitHub sign-ins in Azure; `deploy.ps1`: deploy by hand; `tail.ps1`: live logs
- `.github/workflows/`: `testlab-app.yml` (deploy page on push to `app/`), `testlab-build.yml` (build lab), `testlab-delete.yml` (delete lab). Build and delete share one `concurrency` group.

## Rules that matter

- **The web app can only read, start and stop the VM.** Deleting happens only in `testlab-delete.yml`, which deletes `testlab-<suffix>` and nothing else.
- **The GitHub token behind the Build and Delete buttons is limited to Actions: read and write on this repo.** Never widen it. It is stored in Key Vault as `github-token`.
- **Secrets stay out of commands, files and logs.** The scripts prompt for them.
- **Keep CRLF line endings** on `bicep/main.bicep`, `bicep/testlab.bicep` and `bicep/README.md`.
- **Don't deploy `main.bicep` any other way** than `setup-testlab.ps1`.
- **A push to `app/` deploys the page. It never builds or deletes a VM.**
- Docs stay short and plain. Document every manual fix in `bicep/ACCOUNTS-SETUP.md` (troubleshooting table) and `LEARNINGS.md`, and add a `CHANGELOG.md` entry with each push.

## Working with the owner

- Ask before pushing unless the owner says "push". Push straight to `main`. (An early unrequested push was a mistake.)
- Show options before building anything visual.
- Answers should be short and give the exact command to run.
- The owner runs the PowerShell scripts and Azure commands; Claude can't reach their Azure from its sandbox. Give the exact command and say what to expect.
- The subscription is a student one, which is why the nightly cleanup exists.

## Gotchas already hit

Full list in [LEARNINGS.md](LEARNINGS.md) and the troubleshooting table in [bicep/ACCOUNTS-SETUP.md](bicep/ACCOUNTS-SETUP.md). The ones that cost the most time:

1. A new web app has no code, so it fails with exit code 3 until the deploy workflow runs. Then `az webapp start`.
2. The 401 or white page after the email code was **ID tokens** not ticked on the app registration.
3. A client ID pasted with a hidden line break caused 401s (the script now trims).
4. **403 Site Disabled** means the Free (F1) plan ran out of CPU minutes; B1 is the fallback.
5. `setup-github.ps1` can't save GitHub secrets with a fine-grained token; add the `testlab` environment and four secrets by hand.
6. Azure's "You have successfully signed in" page can't be customised.

## Open items

- **Check the plan tier.** It was set to B1 for a while and should be back on F1:
  `az appservice plan show --name testlab-plan-d3c0 --resource-group vmpanel-d3c0 --query sku.name -o tsv` (revert with `--sku F1`).
- Try **Build lab** and **Delete lab now** on the live page and confirm the results. No report back yet.
- Make the repo public if the environment rule is wanted.
- `/api/health` should show all values true (sign-in, allowed emails, build button, Key Vault values).
- Not built, offered only: noVNC in the owner's `cs` repo dev container for reaching the home iMac. Advice given: reserve the iMac's IP on the router and connect by IP over Tailscale subnet routing (router doesn't serve local names).

## Other repos

- `komorebidev/tango`: source of the patterns (scripts, Bicep, `LEARNINGS.md`). Its `CLAUDE.md` house rules apply to Tango only.
- `komorebidev/ideas`: holds `Lab Cleanup/` (the nightly cleanup docs, corrected to the real `*lab*` pattern).
