---
title: Your first task
description: Download the binary, start the IOLinker web service from the command line, connect a model, complete a conversation and build a visual workflow.
---

# Your first task

Complete one small, inspectable task before adding schedules, remote access or business integrations.

## 1. Download and start

IOLinker is a single binary. No database or runtime needs to be installed: run it from the command line and it starts a web service that you open in a browser.

1. Select the package for your operating system and CPU architecture from the [official download section](https://iolinker.com/#cta):

   | System | Architecture |
   | --- | --- |
   | macOS | Apple Silicon (arm64), Intel (amd64) |
   | Linux | x86_64 (amd64), ARM64, ARMv7 (for example Raspberry Pi, NAS) |
   | Windows | x86_64 (amd64) |

2. Extract and run it (the version in the file name depends on what you downloaded).

   Linux / macOS:

   ```sh
   tar -xvf iolinker-standalone-linux-amd64-v2.5.5.tar.gz
   ./iolinker -p 8080
   ```

   Windows (PowerShell):

   ```powershell
   tar -xvf iolinker-standalone-windows-amd64-v2.5.5.tar.gz
   .\iolinker.exe -p 8080
   ```

   Keep the terminal window open; closing it stops the service.

3. Open <http://localhost:8080> in a browser. macOS and Windows open the browser automatically; for other ports use the `visit address` line in the startup log.

4. Sign in with the account `iolinker` and the initial password `iolinker.com`. Change the password from the account menu right after signing in.

The default port is 80; without `-p` the address is <http://localhost>. For all flags, running in the background and Docker, see [Installation and deployment](deployment).

## 2. Connect a model

1. Open a conversation in the agent workspace. If no usable model exists, the page displays model setup guidance.
2. Use **Quick setup** or **Model settings** to select a provider and enter its required model name, endpoint and API key.
3. Save, return to the conversation and confirm that the model is available before selecting or creating an agent.
4. Keep only necessary tools. Do not authorize files, commands or remote channels for this first task.

Model providers are usually third parties. Prompts, conversations, retrieved snippets and tool data may be sent to them. Saving a configuration does not prove connectivity or available credit.

## 3. Complete a conversation

1. Open the new agent's conversation.
2. Give it a small, explicit task: `Summarize the capabilities you can call and tell me which actions require additional authorization.`
3. Wait for the streamed response and inspect tool cards, errors and task results.
4. Find the saved session in the conversation list and use the trace entry to distinguish the agent session from scheduled tasks.

**Success means:** a readable response appears without model authentication or tool permission errors.

## 4. Build a workflow

1. Switch to workflow mode and use **New** to create an empty flow.
2. Keep the **manual trigger** and add an [LLM node](../llm). Select the model credential and configure its input as required by the interface.
3. Connect the result to [Output](../output), save the flow and execute it manually.
4. Open execution records and inspect node states, inputs, outputs and errors.

**Success means:** the flow has a clear completion state and the output matches the task.

## 5. Extend gradually

- To call workflows over HTTP: read [Sync API](../trigger_sync) and [Async API](../trigger_async).
- For agent-assisted creation and debugging, read [Workflows and troubleshooting](workflows).
- For recurring execution, distinguish [agent schedules](schedules) from workflow Crontab.
- For private reference material, check [knowledge and retrieval](knowledge) prerequisites.
- For human input and approval, read [Forms and collaboration](forms).

## Troubleshooting

- **The browser cannot open the page:** check the `visit address` line in the terminal. If the default port is taken, the service switches to an available port from 9981 upward.
- **macOS says the file cannot be opened:** run `sudo xattr -rd com.apple.quarantine ./iolinker` and start it again.
- **No model available:** check model settings, project context and provider configuration.
- **The task is waiting:** inspect tool authorization, model responses and task status.
- **The package differs from this guide:** guides follow current source; use the installed package's interface.
