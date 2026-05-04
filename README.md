# Project Thinking Trilogy (项目思考三部曲)

A Cowork skill that brings structured thinking methodology to your AI assistant. Inspired by Socratic questioning, first principles thinking, and Occam's Razor — distilled into a practical three-step framework for project decision-making.The idea for this skill comes from ShaneCodeStudio, refined and distilled from his videos

## What It Does

When you face an ambiguous problem or a tough decision, this skill guides Claude through a structured thinking process:

1. **Socratic Questioning (苏格拉底提问法)** — Clarify the problem by asking the right questions before jumping to solutions
2. **First Principles (第一性原理)** — Strip away conventions and analogies, decompose to fundamental truths
3. **Occam's Razor (奥卡姆剃刀)** — Find the simplest solution with the fewest assumptions

## Install

```bash
# Install as a Cowork skill
# From the Claude desktop app, use the skill install command
# or copy the skill folder to your skills directory:
cp -r skills/project-thinking-trilogy ~/.claude/skills/
```

## Usage

In any Claude conversation:

```
/project-thinking-trilogy
```

Or describe your problem naturally — the skill will activate when it detects decision-making or problem-analysis scenarios.

### Example Prompts

- "Should we build a mobile app or focus on the web version?"
- "User retention is dropping — what should we do?"
- "We're considering switching from REST to GraphQL"
- "How should we approach pricing for this product?"

## How It Works

```
Your ambiguous question
    ↓
Step 1: Break it into specific, answerable sub-questions
    ↓
Step 2: Identify fundamental truths, values, and constraints
    ↓
Step 3: Find the minimum viable approach to validate
    ↓
Clear problem definition + insight + actionable plan
```

## Philosophy

Most project mistakes happen not from bad execution, but from solving the wrong problem, over-complicating the solution, or copying competitors without understanding why. This skill enforces disciplined thinking before action.

## Project Structure

```
project-thinking-trilogy/
├── README.md
├── LICENSE
├── package.json
├── .gitignore
└── skills/
    └── project-thinking-trilogy/
        └── SKILL.md          # Core skill definition
```

## Contributing

Contributions are welcome! Feel free to:

- Improve the thinking framework
- Add more examples and anti-patterns
- Translate to other languages
- Suggest new probing questions

## License

[MIT](LICENSE)
