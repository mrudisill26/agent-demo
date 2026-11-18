---
name: arcade-create-interactive-demo
description: Create a draft interactive Arcade by carrying out a learning path in a signed-in browser environment, recording the real actions, editing the steps, and previewing the result.
---

# Create a draft interactive Arcade

Use this workflow when the user provides a learning path or other browser-based instructions, a live environment URL, and the project or account to use. Read [the demo standards](../../DEMO_STANDARDS.md). Apply the user's current requirements and the source lesson to the named environment; do not assume OpenShift or any other particular product.

## Prepare

1. Read the lesson and relevant linked source material. Inspect the signed-in live environment and the named project or account before changing resources.
2. Identify the actions to capture, the expected successful result, and any cleanup. Note any difference between the lesson and the live environment.

## Record the real workflow

1. In Chrome, start Arcade's **Record Interactive Demo** extension and verify that it is actively recording before creating or changing resources.
2. Use Codex browser control to perform the lesson in the live browser environment so Arcade captures the actions. When the lesson uses a CLI, use a browser-based terminal if the environment provides one and it satisfies the lesson. If a required action cannot be performed in the browser, report that limitation instead of silently changing resources outside the recording.
3. Capture the successful result before performing any cleanup. Stop the recorder and confirm the captured Arcade opens in the web editor.

Arcade [describes its capture behavior](https://www.arcade.software/post/how-to-record-interactive-demos): clicks become screenshot steps, while typing, scrolling, and dragging can create video snippets. Inspect the actual capture rather than assuming every action produced usable media.

## Edit and deliver

1. In Arcade's web editor, reduce the recording to a concise learner experience following the shared standards. Keep useful video scenes short, remove noise, and add brief titles and captions.
2. Check the captured frames for sensitive information. Preview the full sequence and test its clickable steps. Fix visible issues before handing it off.
3. Leave the demo unpublished when the user requested a draft. Give the draft link, and state any substitutions, incomplete lesson steps, or capture limitations.

Use the live environment for the demo and the source lesson or repository for instructions and sample material. Do not substitute an unrecorded resource change for a browser action the learner is meant to see.
