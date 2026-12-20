# Blazium Engine ENet Server Module Tests

<p align="center"><img src=".github/readme/card.png" width="100%" alt="ENet Server module tests for Blazium Engine"></p>

**ENet Server:** A dedicated ENet server and client with peer management and packet helpers, outside the high-level multiplayer API.

Main classes: `ENetServer`, `ENetClient`, `ENetServerPeer`, `ENetPacketUtils`.

## Watch it run

<a href="https://github.com/blazium-games/blazium-assets/blob/main/Marketing/Videos/modules/module-enetserver-walkthrough.mp4"><img src=".github/readme/results.png" width="100%" alt="The ENet Server tests running on Blazium 0.9.83"></a>

Recorded on 2026-12-19 with the released Blazium 0.9.83 editor for Windows (Godot 4.8 line): **18 tests, 58 checks, none failing.** [Watch the walkthrough](https://github.com/blazium-games/blazium-assets/blob/main/Marketing/Videos/modules/module-enetserver-walkthrough.mp4) (28 s). It shows the test files, the code of one test and the real run, with nothing typed by hand.

Run the same tests yourself from this folder:

```bash
blazium --headless --path . -s run_tests.gd
```

Read more: [ENet Server on the Blazium blog](https://blazium.app/news/new-enet-module).

This repository contains Autowork tests that comprehensively validate the
functionality of the integrated C++ ENet server implementation within
the [Blazium Engine](https://github.com/blazium-games/blazium).

## Running the Tests

To execute the tests in a headless environment, use the following command
structure against your local Blazium Editor executable:

```bash
blazium --headless --path . -s run_tests.gd
```
