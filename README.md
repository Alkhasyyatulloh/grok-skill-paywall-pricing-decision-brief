# Paywall Pricing Decision Brief for Grok

A paywall and pricing decision skill for Grok that weighs ship, hold, or roll back a price change with the money math shown.

This paywall pricing decision is for creators and builders who use Grok and need a repeatable workflow instead of a one-off prompt. It solves this problem: You want to raise a price or add a paywall and cannot tell if the math survives churn.

**Platform:** for Grok  
**Tier:** Intermediate (Sedang)

> Independent project for Grok. Not official and not endorsed by Grok.

## What it produces

A decision brief: current revenue math, scenarios, churn sensitivity, guardrails, and a ship/hold/rollback call.

## Install

To install this paywall pricing decision: paste `SYSTEM-PROMPT.md` as a system / custom instruction for Grok, then give your request in the chat. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (current price and paying users; conversion and churn if known; what changes for users), then ask it to run the paywall pricing decision workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Template bundle $9 to $19.

Output (shortened):

> Break-even conversion drop, grandfathering plan.

See `examples.md` for three worked examples.

## Guardrails

- No dark patterns, hidden fees, or fake discounts.
- Estimates are scenarios, not revenue promises.

## FAQ

**Is this paywall pricing decision official?** No. It is an independent, MIT-licensed skill for Grok, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Computer Use Agent Task Planner for Grok](https://github.com/Alkhasyyatulloh/grok-skill-computer-use-task-planner)
- [AI Code Review Checklist Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-ai-code-review-checklist)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
