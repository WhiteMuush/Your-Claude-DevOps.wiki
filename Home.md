# Your Claude DevOps: the wiki

This wiki explains **how this configuration is built** and **why each piece sits where it sits**. The repository README tells you how to install it; here we open the hood.

## What this configuration is

A complete Claude Code setup, ready to drop into `~/.claude/`: global rules, 32 skills, a memory scaffold and a plugin declaration. It is deliberately generic, with no personal data, no secrets and no machine-specific paths, so that anyone can install it and then make it their own.

It targets one profile: someone doing **Dev and Ops work who wants to understand**, not just to receive answers. That single intent explains most of the choices documented here.

## The pages

- **[Architecture](Architecture)**: the four channels Claude Code gives you (CLAUDE.md, skills, settings, plugin) and what belongs in each
- **[The skills](The-skills)**: the 32 skills, why they split into two families, and how they trigger
- **[Memory](Memory)**: how persistent memory is organised, and the rule that keeps it from turning into a dumping ground
- **[Installation and maintenance](Installation-and-maintenance)**: what the guided install.sh does, how restore.sh undoes it, how to check it worked, and what to redo after an upstream change

## A sibling project

The same approach was applied to Mistral Vibe, in [Your-Mistral-DevOps](https://github.com/WhiteMuush/Your-Mistral-DevOps). Comparing the two wikis is instructive: the same intent lands very differently depending on what the host agent offers. Claude Code has skills that trigger on their own, plugins and hooks; Vibe has none of that and everything has to be forced through a custom system prompt.
