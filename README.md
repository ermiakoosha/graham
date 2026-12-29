# Graham

Graham is a system of 24 AI agents I built in Claude Code to plan and write social media posts for dental clinics. It's set up for two clinics.

The real files aren't here because they have client work in them. This page explains how it works.

My portfolio: https://ermia-koosha.pages.dev

## How a post gets made

1. Agents do the research and plan the week.
2. Other agents write the posts. They look things up in a folder of files about the clinic first, so the facts and the brand stay right.
3. Checker agents go over each post for brand, dental ad rules and facts.
4. A person reads it and approves it. Nothing goes out without that.

## What it runs on

Claude Code, JavaScript, Python and Git. Photoshop and ElevenLabs are connected through MCP.

Claude Code wrote most of the code. I decided how it should work and tested it.

## What went wrong

Three of the checkers kept catching the same things. One post came back with about 20 notes and a lot of them were repeats. I had to fix the checkers so the person reviewing doesn't read the same note three times.

## Why a person still approves everything

There are rules on what a dental ad can say, so a person signs off on every post.
