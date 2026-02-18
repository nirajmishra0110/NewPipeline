
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a minimal educational Git training repository ("AIsdlc") used for learning Git workflows and SDLC concepts. It contains placeholder demo files and no build system, tests, or application code.

## Repository Structure

- `install.cmd` — Windows CMD bootstrap script for installing Claude Code CLI. Downloads binaries from Google Cloud Storage, verifies SHA256 checksums via `certutil`, and runs `claude install` for shell integration. Supports x64 and ARM64 architectures.
- `DemoProject/` — Demo files for Git practice
- `DemoSFDX/` — Demo Salesforce DX files for Git practice

## Git Configuration

The `.git` directory is located at `C:/Users/16035/.git` (not in the repo root), indicating a git worktree setup. Branches include `main`, `myfeaturebranch`, `devsand`, and `check`. The remote is `https://github.com/nirajmishra0110/NewPipeline.git`.

There are no build, lint, or test commands — this repository has no application code or toolchain.
