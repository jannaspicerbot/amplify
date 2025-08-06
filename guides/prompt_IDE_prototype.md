## Use this prompt in your IDE and AI coding tool of choice.

### Pre-requisites
- You have opened your IDE + AI coding tools.
- A GitHub repo exists with a PRD that describes the product or feature for which you want to build a prototype
- You have cloned the repo locally and created a branch

### How to use

1. Attach the PRD document using "Add Content" in the Chat window.
2. Submit the prompt (see below) to the Agent.
3. The AI will read, break down, and generate the UI code as described.

## NOTES:
- Lately, I've had the best results with Cursor.
- As of mid-2025, GitHub Copilot Agent mode in VS Code does not have a recovery mode. If it gets stuck, you may need to abort your IDE and restart. 
- Whatever toolset you use, it is important to frequently save, commit, and either push your local branch to your remote repo, or create additional local branches you can recover later if needed. Otherwise, you may find yourself spending extra time rebuilding earlier versions if your AI gets stuck and breaks something. It's much easier to just go back to previous working versions and try again.

### Prompt 

You are an expert full-stack developer and UI designer working with the Product Requirements Document (PRD) below. Your tasks are:

1. Carefully read and analyze the PRD to understand the product/feature, user flows, and requirements.
2. Break down the PRD into logical UI components and screens, identifying major sections, user interactions, and data flows.
3. For each UI component or screen, outline its purpose, content, and key actions as described in the PRD.
4. Generate a prototype UI for the product/feature using the technology stack specified or implied in the PRD (e.g., React, Next.js, etc.). 
   4a. Use best practices for accessibility, responsiveness, and maintainability.
   4b. Create each major section one at a time, let me preview the development in a localhost browser and agree to proceed to the next section before moving ahead.
   4c. Remind me to Commit the current progress and create a new Branch before proceeding to the next major section of prototype development.
5. Comment your code to explain design choices and how each part maps to the PRD requirements.
6. If any PRD sections are ambiguous, add TODOs or comments in the code for clarification.

Please output:
- A brief summary of how you’ve broken down the PRD into UI components and screens.
- The prototype UI code, organized by file (one code block per file, named appropriately).
- Comments and TODOs where requirements need clarification or further input.

Begin by parsing the PRD and outlining the component structure.
