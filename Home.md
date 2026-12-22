**English** · [日本語](https://github.com/Garashia/carol-engine/wiki/Japanese)

[Manual](https://github.com/Garashia/carol-engine/blob/main/docs/README.md) · [Getting started](https://github.com/Garashia/carol-engine/blob/main/docs/getting-started.md) · [CLI reference](https://github.com/Garashia/carol-engine/blob/main/docs/cli.md)

## Start with Ember Vale

Run through a forest as a white fox. Jump over the first gap, change the fox’s speed, and try again. In **Carol 0.4.0**, you can edit the same Canvas 2D scene in the **Inspector**, the Smalltalk-inspired **Workspace**, or your terminal.

![A white fox runs through the forest at dusk in Ember Vale](https://github.com/Garashia/carol-engine/blob/main/docs/ember-vale.png?raw=true)

## Play the sample

On Linux, macOS, or Windows with WSL2, install Git, a C++17 compiler, and GNU Make. You can play and edit without npm or an AI account.

```sh
git clone https://github.com/Garashia/carol-engine.git
cd carol-engine
make -j4
./carol check
./carol serve
```

1. Look for `Project OK` and the server URL. Leave the terminal open and visit [the editor](http://127.0.0.1:4173/).
2. Press **Play**. Run with **←** and **→**, then jump with **Space**. Head for the glowing gate on the right. You can finish without collecting all eight crystals.
3. Pass the lantern and fall into the next gap. You’ll return to the lantern with your crystals. Press **Esc** to edit again.

Press **Ctrl+C** in the terminal to stop the server. If the port is busy, start it with `./carol serve 5173` and open the URL it prints.

## Make a copy before editing

Run these commands from the project root after stopping the server. Choose a directory that doesn’t exist yet. Carol copies the scene saved on disk, including any uncommitted edits. Git history and AI job records stay in the original project.

```sh
./carol new ../moon-run
cd ../moon-run
make -j4
./carol serve
```

## Give the fox a boost

Search for `camp` in **Scene** and select **Waystone**. Choose **Inspector → On activate → ＋ Add action → Jump · #fox**. The jump speed defaults to `460`. Press **Play** and compare jumps before and after passing the lantern. Use **Esc** and **Save** to keep the behavior.

The lantern stores the trigger, the target, and the effect. The browser runs the action locally. [Try the same change from the CLI](https://github.com/Garashia/carol-engine/blob/main/docs/behaviors.md) or [read the design notes](https://github.com/Garashia/carol-engine/blob/main/docs/design.md).

## Work with AI

Choose local models, cloud APIs, or coding CLIs for each job. Roles start unassigned. Pick one stage at a time, ask the first model for a plan, or use `--stages 1` for a single stage. When working in a fresh copy, [create a first Git commit](https://github.com/Garashia/carol-engine/blob/main/docs/pipeline.md#1-assign-one-stage-at-a-time) before starting a job.

The commands below preview a task and test the original checkpoint route without calling a model. Run them in the unmodified `carol-engine` directory. The playtest needs Node.js 22 or later.

```sh
./carol ai plan 'Keep collected crystals after a fall'
./carol playtest checkpoint --json
```

## Choose a guide

| Goal | Try it |
| --- | --- |
| [Edit a level](https://github.com/Garashia/carol-engine/blob/main/docs/editor.md) | Change running speed from 176 to 220 and compare landing points. |
| [Add behaviors](https://github.com/Garashia/carol-engine/blob/main/docs/behaviors.md) | Make a gate appear when the fox collects a particular crystal. |
| [Run a playtest](https://github.com/Garashia/carol-engine/blob/main/docs/playtest.md) | Replay a fall or a winning run and compare the results. |
| [Connect models](https://github.com/Garashia/carol-engine/blob/main/docs/providers.md) | Configure Ollama, LM Studio, or cloud APIs for GPT, Gemini, and Claude. |
| [Assign work](https://github.com/Garashia/carol-engine/blob/main/docs/pipeline.md) | Choose the next task after reviewing the previous result. |
| [Share context](https://github.com/Garashia/carol-engine/blob/main/docs/memory.md) | Give an editor a past failure report while keeping a review independent. |
| [Use extensions](https://github.com/Garashia/carol-engine/blob/main/docs/extensions.md) | Write gameplay in C++, Rust, or Lua and build tools in Python or Go. |
| [Export or publish](https://github.com/Garashia/carol-engine/blob/main/docs/publish.md) | Share a single HTML file or publish the game on GitHub Pages. |

[Source code](https://github.com/Garashia/carol-engine) · [Canvas 2D API](https://github.com/Garashia/carol-engine/blob/main/docs/runtime.md) · [Contributing](https://github.com/Garashia/carol-engine/blob/main/docs/CONTRIBUTING.md) · [Report an issue](https://github.com/Garashia/carol-engine/issues)