<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="app/wordmark.svg">
    <img src="app/wordmark-light.svg" alt="BreadShip" width="440">
  </picture>
</p>

<p align="center"><strong>Build with AI. Ship with confidence.</strong></p>

<p align="center">
  <a href="#downloads">Downloads</a> · <a href="#first-run">First run</a> · <a href="#tutorial">Tutorial</a> · <a href="#workflows">Workflows</a> · <a href="#accounts-and-models">Models</a> · <a href="#local-mcp">MCP</a> · <a href="#project-github">GitHub</a> · <a href="#clean-ship">Clean Ship</a> · <a href="#environment-and-production">Delivery</a>
</p>

BreadShip is a desktop workspace for building, maintaining and shipping software with AI. Bring your own project, choose your AI provider, and let Bread organize the work from discovery to delivery. You stay in control of every decision that matters.

## What you can do

- **Understand any project:** explore its code, generate structured documentation and trace decisions back to evidence.
- **Build and improve:** brainstorm ideas, fix bugs, plan features, optimize performance and migrate existing projects with specialist agents.
- **Stay in control:** follow task progress, review proposals and attach existing files without duplicating them.
- **Manage GitHub:** link folders and branches, see synchronization at a glance, and preview the repository or release before you publish.
- **Ship clean:** prepare a release, consolidate fixes, preserve recoverable history and manage older installers.
- **Choose your AI:** connect Codex, Claude, Antigravity, OpenRouter or Ollama independently and select your own model.
- **Learn and stay updated:** explore the interactive English and Brazilian Portuguese tutorial, and receive new-version notifications with in-app updates.

## Downloads

**BreadShip 0.3.4 · Windows and Linux x64**

Use the [official releases page](https://github.com/2ndplayer01-creator/BreadShip/releases) to confirm that **v0.3.4** is available as a stable release. Download the package for your system and its matching checksum.

**Windows security notice.** At the time of scanning, [VirusTotal reported 2/48 detections for Windows](https://www.virustotal.com/gui/file/55dec1ffeb885122693481df0c80caf351837a3f7b7d0db4ed8775ef69d4dc8b/detection) and [0/63 for Linux](https://www.virustotal.com/gui/file/da90daa7ff16eda3c6ab15463b8c5976301daa480c5d6d2ee6f3e12d6811eb5f/detection). We are aware of both Windows alerts. We will investigate their cause and work to address the findings in the next update. Neither alert has been confirmed as a false positive. See the [release notes](CHANGELOG.md#034) for the individual results.

| System | Download | Verify |
| --- | --- | --- |
| Windows x64 | [Full Windows installer](https://github.com/2ndplayer01-creator/BreadShip/releases/download/v0.3.4/BreadShip.Setup.0.3.4.exe) | [SHA-256](https://github.com/2ndplayer01-creator/BreadShip/releases/download/v0.3.4/BreadShip.Setup.0.3.4.exe.sha256) |
| Linux x64 | [Linux AppImage](https://github.com/2ndplayer01-creator/BreadShip/releases/download/v0.3.4/BreadShip-0.3.4-linux-x64.AppImage) | [SHA-256](https://github.com/2ndplayer01-creator/BreadShip/releases/download/v0.3.4/BreadShip-0.3.4-linux-x64.AppImage.sha256) |

[Release notes](CHANGELOG.md#034)

### Upgrading directly from 0.2.8

Save your work and wait for active tasks to finish. Keep the existing installation and profile in place. No intermediate release is required. The migration review shows the last saved state. Changes held only in memory may be missing. Review the history before accepting the conversion to SQLite.

**Windows** — Keep BreadShip open while you start the full installer. The 0.2.8 **Update** button cannot complete this migration. When prompted, exit BreadShip from the system tray. Check the saved history, confirm the migration and use the normal shortcut when the installer asks you to open 0.3.4. The full Windows installation and upgrade sequence was not tested end to end for this release.

**Linux** — Quit BreadShip completely. Keep the old AppImage and open the verified 0.3.4 AppImage in a graphical session. Follow the review prompts.

If migration stops, preserve the profile, installer and recovery files. Follow the recovery prompt. Do not replace the database by hand or open a converted profile with an older version.

### Verify your download

Run these commands in the download folder before launching the package. Adjust the filename if your browser renamed it. Compare all 64 hexadecimal characters against the first hash in the checksum file. **Stop if they differ.** The second Windows checksum line identifies the installed files and should remain intact.

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\BreadShip.Setup.0.3.4.exe'
Get-Content -LiteralPath '.\BreadShip.Setup.0.3.4.exe.sha256'
```

Open the verified full installer under your normal Windows account.

**Linux · terminal**

```sh
sha256sum BreadShip-0.3.4-linux-x64.AppImage
cat BreadShip-0.3.4-linux-x64.AppImage.sha256
```

After the comparison, run `chmod +x BreadShip-0.3.4-linux-x64.AppImage` and open `./BreadShip-0.3.4-linux-x64.AppImage`. The desktop libraries, `unshare` and unprivileged user namespaces must be available. If the launcher reports a sandbox problem, resolve that prerequisite with your system administrator. Keep sandboxing enabled.

### Future updates

The installed app checks [public BreadShip releases](https://github.com/2ndplayer01-creator/BreadShip/releases) without your GitHub account at startup and every six hours. It retries on reconnect. Beta builds accept newer stable releases and GitHub prereleases. Stable builds accept only newer stable releases.

- Choose **What's new** to read the release notes, **Later** to dismiss the offer or **Update** to download, verify and restart. **Update when finished** waits for active work.
- For hands-off downloads, turn on **Help → Download and restart when idle**. This preference starts off. BreadShip waits for tasks to finish, a visible app window and a minute of system inactivity. Choose **Defer** during download or **Cancel wait** before restart. Turn the preference off to stop future automatic downloads.
- BreadShip checks the x64 package and checksum file against their published sizes and GitHub SHA-256 digests, then compares the package with the checksum. It checks saved work before closing. Follow the Windows installer prompts. On Linux, keep the original AppImage in a writable folder you own.
- If verification fails, keep the current installation and retry later. The manual steps above remain available. A matching hash checks file integrity. Follow operating system security prompts and verify the source.

## First run

- A fresh profile starts in English with a light appearance. Switch between English and Português (Brasil) or choose light, dark or system appearance. Changing the interface language preserves conversations, drafts and project files.
- New profiles suggest `C:\Projetos` on Windows and `~/Projetos` on Linux. Choose a writable local folder if prompted. An existing base folder preference is preserved.
- You can explore before connecting an AI account. To run a real task, set up a provider in **Connected accounts** and select the project’s account and model in **Engine room**. Git and deployment tools are needed for the workflows that use them.

## Tutorial

Open **Help → Tutorial** to try the calculator project. Follow the highlighted controls through a fictional account, documentation, a defect, a percentage feature and delivery checks. Choose a chapter to jump to folder linking and branch status, GitHub previews, local MCP, Clean Ship or app updates. If you leave early, you can resume in the same window. Replay works offline. Its recorded screens and simulated destinations leave your own projects and servers alone.

## Projects and documentation

1. Open **Start a project**. Create a folder, open a local project, scan for projects or [import from GitHub](#project-github). Check the project root and editing permissions. Hiding a project leaves its folder on disk.
2. For an existing codebase, choose **Work → Document project**. Select the depth and how to group the specification. Review the proposed plan and follow its progress in **Tasks**.
3. Open **Documentation** to browse by subject or folder, search, inspect diagrams or read the Markdown. Follow a citation back to the file, section or line. Bread’s default specification folder is `_bread_sdd/`.
4. Review pending questions in context. Save decisions against the current document and check for missing files or unfinished phases. A declared depth alone does not establish completion. Use the visual documentation workflow for a browsable site.

Bread recognizes existing documentation and saved editing restrictions. Complete the required documentation before a fix or feature, or use a separate task review when the app offers one. A permission to read a project does not grant unrestricted edits.

## Workflows

| In Work | What to expect |
| --- | --- |
| Brainstorm | Explore alternatives, assumptions and product requirements before choosing a direction. |
| Fix a bug | Record the symptom, investigate causes and review the proposed fix and regression checks. |
| Create a feature | Clarify requirements, inspect the plan and tasks, then review implementation and synchronize the specification. |
| Optimize | Investigate performance and compare results against a baseline. |
| Migrate/rebuild | Map the existing system and decide which behavior to keep, change or retire. |
| Prepare deployment | Review the target, prerequisites and steps for delivery. |
| [Clean Ship](#clean-ship) | Refactor and review what belongs in a delivery. |
| Custom request | Describe a specific outcome, constraints and how to check it. |
| More workflows | Find specialists for planning, architecture, data, interface design, pricing, charts and documentation. |

### Agent cards and tasks

Use **Agent guide** to explore roles and suggested sequences without starting a task. In **Engine room**, follow the handoffs on the agent cards. For example, the detective identifies rules and the architect organizes the structure. Inspect the current step, action or result before deciding what to do next.

Use **Tasks** to find a running, waiting or interrupted request. **Answer in Work** returns to the conversation. Check the project, selected model and last confirmed step before resuming. Queued requests retain their project. A reply to a question and permission to run an operation are separate decisions.

**Help me answer** can send the question and draft to a separate assistant conversation. Review the suggestion, edit it and send it yourself. Check the helper account and model in **Connected accounts → BreadShip AI** before sharing sensitive context.

### Attachments stay at their original paths

Attach up to eight files totaling 20 MiB to a request or answer. Drafts refer to the originals. BreadShip does not copy them into the project. Keep the files available until submission, including while queued. If a file moves or changes, remove it and select it again.

Supported formats include PNG, JPEG, WebP, GIF, PDF, DOCX, XLSX, plain text, Markdown, JSON, CSV, TSV, logs, YAML and XML. Depending on the platform and model, a file may be sent directly, rendered as images or read as text. Extracted text can be partial and OCR can miss visual details. Remove secrets and personal information before sending material to a provider.

## Accounts and models

Each provider is independent. BreadShip bundles no AI provider executables. Select the exact account and model for the project. A provider outage or an incompatible model can stop a task. BreadShip does not silently move the work to another provider. Helper preferences for interpretation or suggested replies are separate from the execution model.

| Provider | Setup and limits |
| --- | --- |
| OpenAI / Codex | Install the official CLI and sign in with ChatGPT for the selected local profile. Account limits apply. See [Codex setup](#optional-codex-setup). |
| Google / Antigravity | Sign in through the official CLI. It manages the active account and quota. A sandboxed ACP session and confirmation of the selected model are required. |
| Claude | Use an Anthropic API key. API usage is billed separately from a Claude chat subscription. |
| OpenRouter | Supply your API key and select a model with the necessary tool and input support. Availability, costs and file support vary by model. |
| Ollama | Start the local service at `127.0.0.1:11434` and select an installed chat model by its exact tag. BreadShip does not download models. |

Ollama can use native tools or structured requests from the selected model. The usual project and command approvals apply. A model that cannot produce a valid request may fail. Without a secure system key store, Ollama history stays in memory.

### Optional Codex setup

On Windows, BreadShip checks the official Store installation for a compatible CLI, version 0.177.4 or newer. Alternatively, on Windows or Linux x64, use Node.js 24 and npm from a trusted directory outside any project. Review the upstream terms and use a fresh, user-owned destination.

```sh
npm install --prefix "$HOME/.breadship-codex" --registry=https://registry.npmjs.org --ignore-scripts --include=optional --no-save --no-audit --no-fund '@openai/codex@0.177.4'
```

Reopen BreadShip and select the account. The desktop verifies the native package against the pinned file inventory before use.

## Local MCP

The optional Model Context Protocol connection starts disabled. It gives a compatible local client access to one registered project on this computer. To begin, ask an agent that can configure your local client:

> Set up BreadShip’s local MCP for **[project name]** only. Confirm the exact folder and client with me. Test the connection by asking for the project name without starting any tasks.

1. Confirm the absolute project folder and arrange an app restart if needed. Use Node.js 24 for this setup. The helper is `resources/app/desktop/mcp-install.cjs` in the Windows installation or the [verified Linux extraction](#licenses-and-library-sources). Keep the helper and its dependencies in place.
2. From the helper directory, run `node mcp-install.cjs install --project "<absolute folder>" --confirm-project "<same absolute folder>"`. Register the returned `client` command and argument list as a local stdio server in the chosen client. Leave credentials in the app profile.
3. Reopen BreadShip, open the authorized project and refresh the client’s tools. Check `breadship_projeto` and discover the available routes with `breadship_fluxos`. Reconnect and renew any task subscriptions after restarting the bridge.

A confirmed documentation request can start a run. Documentation review, bug fixes, features and Clean Ship open local drafts for review. A client can follow status and, where supported, subscribe to task events. It cannot read arbitrary files, open a terminal, send attachments, answer questions, approve actions, push commits or publish releases. Keep the token and loopback endpoint private. A cloud assistant cannot reach `127.0.0.1` on your computer by default.

## Project GitHub

- **Import.** Under **Start a project → Import from GitHub**, paste a public URL or choose a repository with a connected account. Use a new or empty folder. For an eligible public project, **Fork and clone** can create or reuse a matching fork. Canceling the local copy does not undo a fork already requested.
- **Link an existing repository.** Select the account and check the Git root, branch and remote. Bread checks access and the remote branch. Linking alone leaves commits local. If the repository is empty, Bread offers the same first push review.
- **First push.** Use one reviewed root commit on the destination’s default branch. If the folder needs preparation, **Ask Bread to help prepare this folder** opens an editable request. Keep existing history unless you intend to create a new root. Choose **Private** by default. Bread can create an empty private repository with your approval. For an existing public repository you own, choose **Existing public repository** explicitly. Bread checks for workflow files before requesting Actions permissions.
- **Check the preview.** Compare the repository ID, visibility, branch, commit, tree and paths. The local preview approximates the page from the reviewed files. Links are inactive and some images are omitted. A public push exposes the files, message and author details. After confirmation Bread verifies the remote commit and links `origin`. If the outcome is uncertain, check the destination before retrying.
- **Work on branches.** Right-click the project to manage branches. Open a GitHub branch, create a local branch from local main or link a folder already on that branch. Check which folder and branch are active before changing files.
- **Read the branch light.** Green means the checked commits match and the folder is clean. Amber means local edits, commits ahead or a local-only branch. Red means behind, diverged or a binding mismatch. Gray means offline or unverified. Hover for the repository, folder, branch, commit comparison and last check when available. On red, open **Project GitHub** and review the destination and history. Background checks leave both copies unchanged.
- **Transfer commits.** Check the source, destination, account, history and pending changes in the review. An approved push updates a branch. Release assets have a separate review.
- **Release a project.** Use **Project GitHub → Review new release**. Check the synced main branch, version, commit, repository visibility, notes, filenames and hashes. Editing a tracked document requires a local save and a new review after the commit reaches GitHub. If the review expires, choose **Refresh preview**. Check your retained draft against the newly verified destination, commit, tree and assets before confirming again. After confirmation, follow the draft, tag, individual uploads, checksum verification and publication status. If the result is uncertain, check it before retrying. Only this screen can authorize publication. Chat, MCP and commit transfer approvals cannot authorize it.

Windows includes GitHub CLI for the account workflows. On Linux, use an installed GitHub CLI. Project connections are independent of the public app update feed.

## Clean Ship

Use **Work → Clean Ship → Review private archive** to select one earlier private archive beside its project. Check the protected and recoverable byte counts. Clean Ship verifies the inventory, both completion markers and exact byte ranges in retained installers before offering removal. Keep those installers and the recovery instructions in `retention.json`. After an interruption, review the same folder again. Keep incomplete archives intact.

Open **Work → Clean Ship** to bring fixes together and check the affected workflows before delivery. Attach files if needed. Choose **Prepare Clean Ship** to start, or **Back** to leave the draft without starting a task. For example, ask Bread to consolidate the rules that calculate a discount while keeping totals, rounding and refunds unchanged.

Bread Refactor ranks opportunities and routes the selected work to the appropriate specialists. It can restructure a method, simplify a rule, separate modules, reduce coupling, measure performance, align conventions or review unused code. Follow the configured review controls. Removal requires evidence and approval. Compare the affected behavior before and after. Once the code is final, update the documentation and prepare the requested local build.

### Choose a first-release baseline

**Prepare Clean Ship** keeps history by default. For a first release, choose **First release · Review baseline and installers** in the main folder with project-wide editing permission. Nothing starts selected.

1. Check open issues, retained files and the private destination. Expand **Review files** for paths, sizes and SHA-256. Keep current specifications, sources, tests, licenses, required notices, dependencies, skills, settings, unique assets, open work and anything uncertain.
2. Select completed records you recognize. **Archive selection** moves them to a private location outside the project after verification. **Continue without archiving** skips the move. Choose **Prepare first release** to start the usual workflow with your selected model and attachments.
3. Save the backup path and inventory digest. After an interruption, reopen the review. Check `inventory.json` and `SHA256SUMS` against `originals/`. The `verified` marker identifies a checked copy and `complete` records completion. Restore missing files at their original paths and keep conflicting versions.

### Keep or archive installers

Select earlier installers on their own to see retention choices. The current verified Windows and Linux pair stays protected. BreadShip cleans up only its own verified temporary copies.

- **Keep in project** is the default. **Move to private local backup** works without an archive account.
- **Verify published assets** checks an existing release of the connected project. Published assets stay on GitHub.
- **Archive on private GitHub** uses a separate private repository you own. Select a connected account and enter the repository and an existing release ID. BreadShip creates no repository or release. Check the account, destination, filenames, sizes and SHA-256 before confirming. If interrupted, review the same destination again. Matching assets can be reused.

GitHub verification leaves originals in place. **Remove local copies** requires another review and rechecks both the remote download and the local bytes. Use **Recovery receipts** to identify the exact account, repository, release and asset. Check size and SHA-256 before restoring the original filename and path. Reviews expire after five minutes.

### Choose what happens to Git history

Keeping history is the default. Clean Ship does not create a commit or publish anything. To consider a separate local change, open **Project GitHub → Review new local root**. Review the folder, author and file hashes. Select the current files you want in the first commit. **Keep history** cancels the review.

**Create verified backup and root commit** saves the working files, including ignored files, and the original Git data privately. A connected repository also needs verifiable refs and accessible release metadata and assets. Review stops if required evidence is unavailable or the project changes. A local-only backup makes no claim about remote releases.

The new local `main` contains one root commit with your chosen files. Other working files stay in the same folder. The original remote repository is untouched. Save the private backup location and manifest digest shown on completion. The backup may contain secrets. For a future first transfer, review an empty destination separately. Private is the default.

## Environment and production

Open **Environment and production** and check **Deployment** for the selected destination. For local and SSH targets, review the last verified active revision and check time, any pending revision and the latest recorded result. These records show what was verified at the time. Local checks cover this computer only. SSH history can become stale, and sending a revision alone does not confirm activation.

| Goal | What to review |
| --- | --- |
| Preview locally | Check the local address, port and project folder. Docker projects need a running Docker engine and the project’s Compose recipe. |
| Serve a static version | Use a committed, built public folder containing `index.html`. Keep the production copy separate from the development folder. |
| Allow public access | Experimental Cloudflare Tunnel access starts off. It requires a separately configured named tunnel, credentials and DNS. Approve the displayed domain, version and port. Start with nonsensitive static files. Live public-domain operation remains unverified. |
| Update over SSH | Confirm the OpenSSH identity, port, key and remote repository root. Match the approved versioned recipe to that environment and tested revision. Review each available step and its result. If an operation is unconfirmed, use **Check result** before retrying. |
| Use Vercel | Vercel stays **Not verified**. **Open Vercel dashboard** opens the dashboard in your browser. Select your project there to check its deployment. |

## Verification and feedback

The tutorial uses simulations. Review the release notes for platform-specific limits. A matching checksum confirms file integrity. It does not establish compatibility with your desktop, AI provider or deployment environment.

Open **Help → Prepare feedback** to create a local summary with the app version, platform, workflow and issue. Review and copy it, then add the expected result and the last step you saw before sharing it through your chosen channel. BreadShip sends nothing automatically. A small fictional example is often enough. Remove tokens, absolute paths, private repository details and customer data from screenshots and logs.

## Licenses and library sources

See `resources/app/LICENSE` for binary use and the full inherited MIT license. Original new BreadShip code covered by the proprietary terms is reserved to its rights holders. If made available, that source may be viewed and studied. Reuse or redistribution requires permission, subject to statutory and platform rights. Existing MIT and other component grants continue to apply. The Bread engine, included specialists, font, calculator and npm components carry their own licenses and notices. For the bundled diagram code see `resources/app/node_modules/mermaid/dist/mermaid-NOTICES.txt`. Electron and Chromium notices are beside the executable.

Both x64 packages use FFmpeg under LGPL 2.1 or later and ELK and elkjs under EPL 2.0. Platform components include StdUtils on Windows and libfuse on Linux under LGPL. You may modify, relink or replace the libraries and reverse engineer the application to debug those modifications.

- **Windows:** Open the installation folder containing `BreadShip.exe`, then `resources\third-party\SOURCES.txt`.
- **Linux:** From a writable folder, run `./BreadShip-0.3.4-linux-x64.AppImage --appimage-extract` on the verified image. Open `squashfs-root/resources/third-party/SOURCES.txt`.

That directory contains the license texts, compressed source archives and build and replacement instructions, including the MPL 2.0 go-version source on Windows. No repository account is needed to read or extract them.
