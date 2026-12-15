# 🛡️ Shieldsel

**Check how a message might land before you send it.**

Shieldsel is a prompt for AI assistants, designed with neurodivergent people (autistic, ADHD and others) in mind. It reads a draft, says how the recipient might take it differently from what you mean, and suggests a rewrite in your own voice. You decide what to send.

## What it looks for

- Bluntness, or a missing greeting or softener, read as anger or coldness
- Very short replies, read as disinterest
- Long explanations or repeated follow-ups, read as arguing or pressure
- Literal questions, read as a challenge
- Figures of speech or indirect requests taken literally
- Generalisations in a conflict ("you always"), read as an attack

It judges the whole message in context, not single words.

## Example

**You write:** "Why did you change the time?"

**What I think you mean:** You want to understand the reason for the change.

**How it might land:** "Why did you" might sound like a complaint.

**Rewrite:** "No problem with the new time, just curious: why did it change?"

(Use it only if the new time really is fine with you.)

## Safety comes first

If a message suggests you may be thinking about suicide or self-harm, or may be in danger, Shieldsel does not rephrase it. It asks you directly how you are and points you to help. It will not help word things so that danger stays hidden.

## When it is not a misunderstanding

Some messages hurt or pressure people even when understood correctly. Shieldsel will say so and help you state what you need another way.

## Limits

- It is a prompt, not a program: answers can differ between runs and models.
- It cannot know how a specific person will react.
- It only knows the context you give it.
- It is not therapy, diagnosis or crisis support.
- Messages you paste are handled by the AI service you use, so remove private details you do not want to share with it.

## Installation

Add `SKILL.md` as a skill, or paste its contents (without the header between the `---` lines) into your assistant's custom instructions. Then ask, for example: "How might this come across to my boss? [message]"

## Contributing

Useful contributions are anonymised real examples of misreadings, cases where Shieldsel got it wrong (including false alarms), and translations. Please share other people's messages only with their permission.

## Background

The project draws on the idea of the **double empathy problem** (Milton, 2012): misunderstandings between autistic and non-autistic people go both ways. Shieldsel helps with one side of the conversation; it does not mean that side is the one at fault. The tool itself has not been scientifically validated.

## License

MIT
