<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <img src="docs/assets/banner-light.svg" width="100%" alt="MineCompanion">
  </picture>
</p>

<p align="center">
  <strong>An AI companion who joins your Minecraft world.</strong><br>
  Talk in chat, explore together, and pick up where you left off.
</p>

<p align="center">
  <a href="#download"><img src="docs/assets/version.svg" alt="v0.2.0-preview.1"></a>
  <a href="client-mod/README.md"><img src="docs/assets/minecraft.svg" alt="Minecraft Java 26.1 · Fabric"></a>
  <a href="LICENSE"><img src="docs/assets/license.svg" alt="MIT License"></a>
</p>

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
  <br><br>
  <a href="#quick-start"><strong>Quick start</strong></a>　·　<a href="#download">Download</a>　·　<a href="#playing-together">Play guide</a>　·　<a href="#faq">FAQ</a>　·　<a href="#architecture">Architecture</a>　·　<a href="docs/README.md">Docs</a>　·　<a href="CONTRIBUTING.md">Contribute</a>
</p>

<p align="center">
  <a href="docs/assets/launcher.webp"><img src="docs/assets/launcher.webp" width="41%" alt="macOS launcher connected to the world"></a>
  <a href="docs/assets/meadow.webp"><img src="docs/assets/meadow.webp" width="55%" alt="Alex and MineCompanion in a meadow by the water"></a>
</p>

MineCompanion is a local desktop companion for **Minecraft Java Edition**.

She joins as a separate in-world character and talks with you in chat.  
Gather, craft, follow and explore requests go through registered game skills.

You can keep the model on your computer.  
You can also connect an online provider when you choose.

Ask her to make a stone pickaxe.  
She can check her inventory, work out which tools are missing, and look for materials.

Ask her to remember your base.  
She can recall its coordinates when you return to the same save.

![Ask MineCompanion to remember the base and recall its coordinates in chat](docs/assets/chat.webp)

<details>
<summary>See the status panel, inventory and default skin</summary>

<p align="center">
  <a href="docs/assets/status.webp"><img src="docs/assets/status.webp" width="49%" alt="Task, health, hunger, dimension and position"></a>
  <a href="docs/assets/inventory.webp"><img src="docs/assets/inventory.webp" width="49%" alt="Empty equipment and inventory slots alongside a recalled habit"></a>
</p>

![The bundled Slim skin in daylight](docs/assets/companion.webp)

[Capture notes](docs/README.md#screenshots) · [Launcher animation](docs/client/refresh/intro.mp4)
</details>

## Contents

- [What you can do together](#what-you-can-do-together)
- [Highlights](#highlights)
- [Quick start](#quick-start)
- [Download](#download)
- [Choose a model](#choose-a-model)
- [Set up Minecraft](#set-up-minecraft)
- [Playing together](#playing-together)
- [Run from source](#run-from-source)
- [System requirements](#system-requirements)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Preview status](#preview-status)
- [Architecture](#architecture)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## What you can do together

| While you play | What your companion does |
| --- | --- |
| Explore | Follow you, scout nearby resources and keep track of places you name. |
| Gather and make things | Break recipes into prerequisites, collect materials, craft, smelt and hand items over. Check the result against inventory changes. |
| Find food | Look for something to eat when you ask, or when hunger drops and supplies allow. |
| Change plans | Switch tasks, pause and resume supported work, or ask you for supplies or directions when blocked. |
| Stay safe | Watch health and hunger, eat when supplies allow, and react to nearby danger. |
| Return later | Recall preferences and habits from conversation. Keep shared events and landmarks tied to the right save. |

These behaviours are implemented in the current runtime.

This public preview still needs live join, chat and in-world task checks.  
See [Preview status](#preview-status).

## Highlights

- **A player in the world.**  
  The companion is a Mineflayer character with her own inventory, health and position.  
  She walks, gathers and crafts through ordinary game actions.
- **In-game chat.**  
  The Fabric client mod opens a dedicated chat on **G** and a quick composer on **Y**.  
  The profile pane shows tasks, health, inventory and equipment.
- **Local-first models.**  
  Download **Qwen3.5-4B** for offline inference, or import a compatible GGUF file.  
  You can also connect OpenAI, Anthropic Claude, Google Gemini, DeepSeek or an OpenAI-compatible service.
- **Checked actions.**  
  Python plans item goals from Minecraft 26.1 recipes and runs only registered skills.  
  It verifies collect, craft, smelt, give, eat, hunt and navigation results against observations.
- **Save-aware memory.**  
  Preferences follow the player and companion.  
  Shared events and landmarks persist when the Fabric client can identify the local save.
- **Standalone desktop app.**  
  The preview installers include the inference engine, client mod and Fabric API.  
  You can open the app before downloading a model.

The desktop interface is mostly in Simplified Chinese.  
Model settings can follow the system language.

> [!NOTE]
> This is an unofficial project.
>
> It is independent of Mojang and Microsoft.  
> The preview installers do not include Minecraft, Java, Fabric Loader or model weights.

## Quick start

1. [Download](#download) the installer for your computer and open **MineCompanion**.
2. In **设置 → 模型** (Settings → Model), download **Qwen3.5-4B**, import a GGUF file, or add an online provider.  
   Then select **保存并返回** (Save and return).
3. Prepare a **Minecraft Java 26.1** instance with **Fabric Loader 0.20.1** and **Java 25**.
4. In **设置 → 客户端 Mod** (Client mod), install the bundled client mod and Fabric API into that instance.
5. Open a single-player world to LAN on a trusted network, then click **启动伙伴** (Start).  
   After she joins, close the Minecraft menus and press **G**.

Minecraft, its launcher, Java and Fabric Loader stay on your game side.  
The installer does not download the game.

> [!TIP]
> You can open the app first.
>
> Look around before downloading a model.  
> Local inference starts only after you choose a model and save the settings.

## Download

**[Download v0.2.0-preview.1](https://github.com/Pawvelle/MineCompanion/releases/tag/v0.2.0-preview.1)** · [Course walkthrough](docs/COURSE_ACCEPTANCE.md#english-quick-check) · [Release notes](docs/release-0.2.0-preview.1.md#english) · [SHA-256 checksums](https://github.com/Pawvelle/MineCompanion/releases/download/v0.2.0-preview.1/SHA256SUMS)

The same standalone app targets all three platforms.  
It includes the local inference engine, Minecraft client mod and Fabric API.

**Model weights are a separate, optional download.**

You can open the app offline without a model, Conda, Python, Node.js or a terminal.  
Minecraft and its launcher are separate.

| Computer | Preview installer |
| --- | --- |
| Mac with Apple silicon, macOS 15 or later | [MineCompanion-0.2.0-macOS-arm64.dmg](https://github.com/Pawvelle/MineCompanion/releases/download/v0.2.0-preview.1/MineCompanion-0.2.0-macOS-arm64.dmg) |
| Windows 11 on Intel or AMD, x64 | [MineCompanion-0.2.0-Windows-x64-Setup.exe](https://github.com/Pawvelle/MineCompanion/releases/download/v0.2.0-preview.1/MineCompanion-0.2.0-Windows-x64-Setup.exe) |
| Windows 11 on Arm, ARM64 | [MineCompanion-0.2.0-Windows-arm64-Setup.exe](https://github.com/Pawvelle/MineCompanion/releases/download/v0.2.0-preview.1/MineCompanion-0.2.0-Windows-arm64-Setup.exe) |

### macOS

Check **Apple menu → About This Mac** for an Apple M-series chip.  
Open the disk image, drag **MineCompanion** to **Applications**, then launch it from there.

This build has an ad hoc signature only.  
It has no Developer ID signature and no Apple notarization.  
[Gatekeeper](https://support.apple.com/en-us/102445) may block the app. Keep Gatekeeper enabled.

### Windows

Check **Settings → System → About → System type**.  
Run the matching setup wizard for your user account, and choose whether to add a desktop shortcut.  
Then open **MineCompanion** from Start.

If the system runtime is missing, Setup offers to download and verify Microsoft Visual C++ directly from Microsoft.  
Review its terms and follow the prompts.  
Windows may request administrator approval or a restart.

On Arm, Windows emulates the x64 installer.  
The app and bundled runtimes target native ARM64.

The installers are unsigned.  
[Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/) may warn about an unfamiliar app. Keep it enabled.  
Both architectures have been tested on hosted runners.  
Windows 11 consumer hardware still needs testing.

> [!WARNING]
> The preview installers are unsigned.
>
> Gatekeeper or SmartScreen may warn about this build.  
> Keep those protections enabled.  
> Do not disable system security to force the app open.

## Choose a model

You can explore the app first.  
When ready, open **设置 → 模型** (Settings → Model).  
Much of the interface is in Simplified Chinese.

<p align="center">
  <a href="docs/assets/model-manager.png"><img src="docs/assets/model-manager.png" width="680" alt="Model settings before download, showing Qwen3.5-4B, the storage folder and GGUF import"></a>
</p>

| Option | How to set it up |
| --- | --- |
| Recommended local model | Choose **本地 llama.cpp** and click **Download model**. The app downloads **Qwen3.5-4B** (Q4_K_M GGUF, 3.03 GB) only on request. It checks the file size and SHA-256 before selecting the model. You can then run inference offline without restarting the app. |
| Your own local model | Choose **本地 llama.cpp → Import…** and pick a compatible `.gguf` file. The app reads it in place. Leave **Engine (optional)** blank to use the built-in engine. |
| Online service | Choose OpenAI, Anthropic Claude, Google Gemini, DeepSeek or OpenAI-compatible. Enter the model ID and API key, then confirm the provider's Base URL. You can skip the local download entirely. |

Select **保存并返回** (Save and return).  
If a companion is already running, stop it and start it again to switch models.

**Pause** keeps partial downloads for **Resume**, even after closing the app.  
**Cancel** discards the partial download.

Use **Show folder** or **Move…** to manage storage.  
The folder in the screenshot is an example.  
App upgrades normally reuse the model.  
[Model source on Hugging Face](https://huggingface.co/ggml-org/Qwen3.5-4B-GGUF/tree/8d43d974efc48399cb58957ad49c8b26bf5a109c) · [Version, checksum and Apache-2.0 license information](models/manifest.json)

> [!WARNING]
> Online services may incur charges.
>
> Conversations, game context and relevant memories may be sent to your provider.  
> Keys are stored per provider and service URL.  
> When upgrading from the source version, check the URL and enter your key again.  
> If secure storage is unavailable, you may need to enter the key again next time.

> [!TIP]
> Confirm the local model first.
>
> After a local download finishes, use **测试模型连接** (Test connection).  
> You can then disconnect from the internet and test again to confirm offline inference.  
> Reconnect before the first companion startup.

## Set up Minecraft

1. Sign in through your Minecraft launcher.  
   Create a dedicated **Minecraft Java 26.1** instance with **Fabric Loader 0.20.1** and **Java 25**.  
   [Prism Launcher](https://prismlauncher.org/) is one option.  
   Launch the instance once, then quit the game and other Java applications.
2. In MineCompanion, open **设置 → 客户端 Mod** (Client mod).  
   Pick the detected instance or use **选择实例目录…** to locate it.  
   Check the path carefully.  
   Profiles sharing a game folder also share installed mods.
3. Click **安装或修复** (Install or repair) if offered.  
   MineCompanion backs up replaced files and checks the bundled client mod and Fabric API.  
   Click **重新检查** to check again after changes.
4. Start the same instance and enter a single-player world.  
   On a trusted network, choose **Esc → Open to LAN → Start LAN World**.  
   Repeat each time you reopen the world.  
   Cheats are unnecessary.
5. Check the detected player and model.  
   If the world requires authentication, select **设置 → 游戏连接 → 微软账号**.  
   Use a separate licensed Minecraft account for your companion.  
   Click **启动伙伴** (Start) and follow any Microsoft sign-in prompts.  
   Once the companion joins, close the Minecraft menus and press **G**.

**Connect to the internet for first companion startup.**

The app downloads and verifies [three components](docs/BRIDGE_LICENSES.md) directly from npm.  
Allow about 27 MB of traffic and 600 MB of free space.  
The app reuses this installation.

Use the default offline LAN option only where the server allows offline identities and bots.  
Offline model inference does not change Minecraft's account requirements.  
The server does not need the MineCompanion mod.

> [!NOTE]
> Reopen LAN each time you reopen the save.
>
> The companion joins the world you opened.  
> Other players on the same LAN may be able to join too.  
> Use this only on a trusted network.

> [!WARNING]
> Full play has not been verified in this preview.
>
> On macOS, the mod loaded in Minecraft 26.1.  
> Both chat panels opened, and the LAN port was reported.  
> The test world required authentication.  
> A companion joining with a second account, live chat and in-world tasks remain unverified.

## Playing together

| Key | Action |
| --- | --- |
| <kbd>G</kbd> | Open chat. Select **资料** for tasks, health, inventory and equipment. |
| <kbd>Y</kbd> | Open quick chat without leaving the game view. Press **Enter** to send. |
| <kbd>T</kbd> | Open vanilla chat. Others may see it. The launcher keeps companion chat separate by default. |
| <kbd>Esc</kbd> | Go back or close the panel. The current task keeps running. |

Try a short request in Chinese.  
When a task is blocked, the chat panel can suggest ways to help.  
You can bring the missing item or lead the way.

- **陪我去附近探索。** Explore nearby with me.
- **帮我找点吃的。** Find us something to eat.
- **帮我制作一把石镐。** Make me a stone pickaxe.
- **先停一下，过来跟着我。** Pause and follow me.
- **继续刚才没有完成的事情。** Resume the previous task.

**Task controls.**  
Use **继续** when a task can resume.  
**停止** in chat cancels the task.  
**停止伙伴** in the launcher disconnects the companion and shuts down services started by the launcher.

**Memory.**  
Try `记住这里是基地` (mark home) and `基地在哪？` (where is home?).  
Use `查看自动记忆`, `关闭自动记忆` or `清空自动记忆` to review, disable or clear automatic memories.  
Clearing these leaves manual notes and history intact.

Preferences follow the player and companion.  
Shared events and locations need a recognized local save to persist across sessions.  
Manual connections lack that save identity.  
[Memory and privacy](docs/client/memory.md)

**Appearance.**  
In **设置 → 伙伴外观**, preview a **64×64 PNG**.  
Pick **Classic** or **Slim**, or restore the official Slim skin.  
Changes apply live to the paired offline companion on this client.  
Other players do not receive the skin.  
[Client guide](docs/client/client-refresh.md)

> [!TIP]
> Use **G** for companion chat.
>
> Vanilla **T** chat may be visible to other players.  
> Open **资料** when you want live task, health and inventory values.  
> Use those panel values instead of relying on a model reply.

## Run from source

Source development uses CPython 3.12 or 3.13, Node.js 22.23.5 and JDK 25.  
From the repository root:

```sh
conda env create -f environment.yml
conda activate minecompanion
python scripts/setup.py
python -m pip install -r desktop/requirements.txt
python -m desktop.app
```

Use Mock mode when you only need the desktop UI: `python -m desktop.app --mock`.  
Full setup, tests and packaging live in [Development and testing](docs/DEVELOPMENT.md) and [Packaging and distribution](docs/DISTRIBUTION.md).

## System requirements

- Use a [listed platform](#download), Minecraft Java **26.1**, Java **25** and Fabric Loader **0.18.4** or later.  
  The desktop app supplies Fabric API **0.145.1+26.1**.  
  Your Minecraft launcher manages Java and Fabric Loader.
- For the recommended model, we recommend **4 GB** of extra disk space and **16 GB of RAM**.  
  An online provider uses less local memory and needs internet access.

## FAQ

<details>
<summary>Does the installer include Minecraft or the model?</summary>

No.

Minecraft, the launcher, Java 25 and Fabric Loader stay on your game side.  
Model weights are a separate download.  
You can open MineCompanion before choosing a model.
</details>

<details>
<summary>Do I need Python, Node.js or a terminal?</summary>

Not for the preview desktop app.

The installer includes the local inference engine, client mod and Fabric API.  
Source development is separate. See [Run from source](#run-from-source).
</details>

<details>
<summary>Can I use the app without an internet connection?</summary>

You can open the app offline.

The recommended local model still needs a first download.  
First companion startup also downloads about 27 MB of npm packages.  
After the model is verified, local inference can run offline.  
Minecraft account checks still follow the world's rules.
</details>

<details>
<summary>Do I need a second Minecraft account?</summary>

Yes, when the world requires authentication.

Use a second licensed account for the companion.  
The default offline LAN option works only where the server allows offline identities and bots.  
This preview has not yet verified joining with that second account.
</details>

<details>
<summary>Why is most of the interface in Chinese?</summary>

The shipped desktop and in-game panels are mostly in Simplified Chinese.

Model settings can follow the system language.  
English readers can still follow the labels in this guide.
</details>

<details>
<summary>Will other players see companion chat or the custom skin?</summary>

Companion chat stays in the **G** and **Y** panels by default.

Vanilla **T** chat may be visible to others.  
A custom skin is rendered only on this client and is not sent to other players.
</details>

<details>
<summary>Will she remember my base after I change worlds?</summary>

Preferences stay with the player and companion. Places depend on save identity.

Preferences follow the player and companion.  
Shared events and landmarks persist when the Fabric client can identify the local save.  
Manual connections keep those records for the current session only.  
[Memory and privacy](docs/client/memory.md)
</details>

<details>
<summary>Is this an official Minecraft product?</summary>

No.

MineCompanion is an unofficial project under the [MIT License](LICENSE).  
Third-party components keep their own licenses.
</details>

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Download interrupted or model fails to load | Check free disk space, then select **Resume** or **Verify** in model settings. Close memory-heavy apps and try **测试模型连接** (Test connection). |
| Waiting for a world | Open the world to LAN again. To connect manually, enable **设置 → 游戏连接 → 手动填写服务器和玩家信息**. Enter the host (`127.0.0.1` on this computer), current LAN port and exact player name. Save and restart the companion. |
| The companion cannot join | Check the current port, the server's account requirements and its rules for bots. Use a different name for the companion. |
| Fabric reports an error or G does nothing | Quit Minecraft, recheck the instance and look for duplicate mod versions. Check key bindings and close other menus before pressing G. |
| Moving from a source checkout | Import the existing GGUF directly. To bring over memories, stop the companion, open **设置 → 高级选项 → Import from source…** and choose the old project folder. Keep a backup. |

Difficult terrain and missing materials can stop a task.  
Models can misremember events.  
Use the status panel for live values.

[Report an issue](https://github.com/Pawvelle/MineCompanion/issues) with sensitive details removed.  
Keep credentials, saves and plaintext memories private.

## Preview status

> [!WARNING]
> Full play still needs verification.
>
> Recorded checks cover desktop install and launch, and local model download or reuse.  
> They also cover Fabric panel opening and LAN port discovery.  
> See the [release notes](docs/release-0.2.0-preview.1.md#english) for the tested environments.  
> Joining with a second licensed account, live companion chat and in-world tasks still need verification.  
> Windows 11 consumer hardware also still needs testing.  
> Keep Gatekeeper and SmartScreen enabled.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-dark.svg">
  <img src="docs/assets/architecture-light.svg" width="100%" alt="Desktop and Fabric connect to Python, which calls models and controls the companion through Mineflayer">
</picture>

The [launcher](desktop/) reads local world information from the [Fabric client](client-mod/) and starts the session.  
The [Python runtime](companion/) combines observations, memory and model decisions, checks permissions and verifies results.  
The [Node bridge](bridge/) connects the companion to the game and reports what happened.

| Layer | Role |
| --- | --- |
| Desktop and Fabric client | Discover the local world, manage the session, and keep companion chat separate from vanilla chat. |
| Application Controller | Own the companion lifecycle, model selection, game connection and cleanup. |
| Agent runtime | Build context, plan item goals, choose a registered skill, and continue only after a checked result. |
| Skills and scheduler | Validate parameters and permissions, run one game action at a time, and invalidate stale decisions after stop. |
| Memory and survival | Store preferences and save-scoped events. Preempt a task for eating or retreat, then resume supported work. |
| Model gateway | Use one decision schema for local llama.cpp and the supported online adapters. |
| Mineflayer bridge | Connect to the world, execute allowlisted actions, and return the actual outcome. |

```mermaid
flowchart LR
  Desktop["Desktop launcher"] --> Controller["Application Controller"]
  Fabric["Fabric client"] --> Controller
  Controller --> Agent["Python Agent"]
  Agent --> Models["llama.cpp or online APIs"]
  Agent --> Memory["Local memory"]
  Agent --> Skills["Registered skills"]
  Skills --> Bridge["Mineflayer bridge"]
  Bridge --> World["Minecraft world"]
```

[Architecture](docs/ARCHITECTURE.md) · [API contracts](contracts/) · [Research and benchmarks](docs/README.md#research) · [Development and testing](docs/DEVELOPMENT.md) · [Packaging and distribution](docs/DISTRIBUTION.md) · [Contributing](CONTRIBUTING.md)

## Acknowledgements

**Runtime.**  
[Mineflayer](https://github.com/PrismarineJS/mineflayer) and [Pathfinder](https://github.com/PrismarineJS/mineflayer-pathfinder) connect and move the companion.  
[minecraft-data](https://github.com/PrismarineJS/minecraft-data) supplies items and recipes.  
[Fabric API](https://github.com/FabricMC/fabric-api) and [Qt for Python](https://doc.qt.io/qtforpython-6/) power the interfaces.  
[llama.cpp](https://github.com/ggml-org/llama.cpp) runs [Qwen](https://huggingface.co/ggml-org/Qwen3.5-4B-GGUF) locally.

**Adaptations.**  
[Mindcraft](https://github.com/mindcraft-bots/mindcraft) and [Mindcraft CE](https://github.com/mindcraft-ce/mindcraft-ce) informed ports of resource planning, memory and task controls.  
[Voyager](https://github.com/MineDojo/Voyager) and [MineDojo](https://github.com/MineDojo/MineDojo) informed adaptations of context handling, observations and verification.  
[Source mapping](docs/REFERENCES.md) · [Notices](docs/THIRD_PARTY_NOTICES.md)

**Research.**  
We studied [Numen AI](https://github.com/Dwinovo/minecraft-numen) and [Baritone](https://github.com/cabaletta/baritone) for interaction and navigation.  
The runtime design draws on research into [LangChain](https://github.com/langchain-ai/langchain), [LangGraph](https://github.com/langchain-ai/langgraph), [OpenAI Agents SDK](https://github.com/openai/openai-agents-python), [AutoGen](https://github.com/microsoft/autogen), [CrewAI](https://github.com/crewAIInc/crewAI), [Pydantic AI](https://github.com/pydantic/pydantic-ai) and [Google ADK](https://github.com/google/adk-python).  
These projects are research references only.  
[Papers and design notes](docs/agent-v3/situated-research.md)

## License

This release uses Qt, PySide6 and Shiboken 6.11.1 under LGPLv3.  
You may replace these shared libraries with compatible modified versions and reverse engineer the application to debug your changes.

MineCompanion is released under the [MIT License](LICENSE).  
Third-party components retain their own licenses.  
See [distribution notices and source information](docs/DISTRIBUTION_LICENSES.md).

This unofficial project is independent of Mojang and Microsoft.  
It is neither sponsored nor endorsed by them.
