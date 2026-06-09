# Code Editing Agent

A code-editing agent built with Go and Claude.

## About

This project is a tutorial implementation following [How to Build an Agent](https://ampcode.com/notes/how-to-build-an-agent). It creates a CLI agent powered by Claude that can read, list, and edit files on your behalf through a conversational interface.

## Prerequisites

- Go 1.25+
- An [Anthropic API key](https://console.anthropic.com/)

## How It Works

The agent runs a multi-turn conversation loop: your input is sent to Claude along with the full conversation history. Claude can request tool calls to interact with the filesystem, the agent executes them and returns results, and the loop continues until Claude produces a final text response. Tool schemas are generated dynamically from Go structs using JSON schema reflection.

## Tools

| Tool         | Description                                  |
| ------------ | -------------------------------------------- |
| `read_file`  | Read the contents of a file                  |
| `list_files` | List files in a directory                    |
| `edit_file`  | Replace text in a file, or create a new file |

## Reference

- Tutorial: https://ampcode.com/notes/how-to-build-an-agent
- Anthropic Go SDK: https://github.com/anthropics/anthropic-sdk-go
