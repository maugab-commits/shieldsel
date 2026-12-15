# 🛡️ Shieldsel

**A neurodivergent-friendly communication translator that detects potential misinterpretations before you send messages.**

## 🎯 What Shieldsel Does

Shieldsel analyzes your message before sending and identifies linguistic patterns that neurotypical people might misinterpret negatively. It explains why those patterns trigger certain reactions and suggests alternative ways to express the same intention without triggering those reactions.

**Think of it as a "communication firewall" that protects you from being misunderstood.**

## 💡 The Problem It Solves

Neurodivergent people (autistic, ADHD, etc.) often have brilliant intentions but express them in ways that neurotypical systems misinterpret as:
- Manipulation (when you're just being logical)
- Aggression (when you're just being direct)
- Emotional blackmail (when you're just expressing fear)
- Obsession (when you're just showing genuine interest)

This leads to:
- Unfair labels ("you're a manipulator")
- Social isolation
- Burnout from constantly trying to "translate" yourself
- Institutional punishment (schools, workplaces)

Shieldsel helps you **protect yourself from these misinterpretations** without changing who you are.

## 🧠 How It Works (Pure Heuristic Logic)

Shieldsel uses a **deterministic, heuristic-based algorithm** that analyzes the linguistic features of your message using universal rules from communication theory, pragmatics, and psychology.

✅ **Transparent**: You can see exactly why something was flagged  
✅ **Auditable**: Anyone can review the logic rules  
✅ **Lightweight**: Runs anywhere, no special hardware required  
✅ **Open Source**: Community-driven rule refinement  

### The Heuristic Approach

Shieldsel analyzes the **linguistic features** of your message:

**Feature 1: Absolute Language Detection**
- Detects words like "always," "never," "everyone," "nobody"
- Flags generalizations that neurotypical systems interpret as attacks
- Suggests specific, evidence-based alternatives

**Feature 2: Conditional Affection Detection**
- Detects structures like "If you loved me, you would..."
- Flags conditional statements that trigger guilt responses
- Suggests direct vulnerability expressions

**Feature 3: Extreme Consequence Detection**
- Detects mentions of death, permanence, or irreversible outcomes in emotional contexts
- Flags language that triggers crisis alarms in neurotypical systems
- Suggests ways to express depth of feeling without extreme words

**Feature 4: Projection Detection**
- Detects "you are the one who..." without specific evidence
- Flags accusations that lack concrete examples
- Suggests "I feel" statements with specific situations

**Feature 5: Repetition Pressure Detection**
- Detects multiple questions or confirmations in short timeframes
- Flags patterns that neurotypical systems interpret as pressure
- Suggests single, clear requests

**Feature 6: Invalidating Language Detection**
- Detects "you're imagining it," "that never happened," "you always exaggerate"
- Flags language that denies others' reality (gaslighting patterns)
- Suggests validation-first responses

### The Algorithm Flow

1. Input: Your message text
2. Extract linguistic features (absolutes, conditionals, extremes, etc.)
3. Apply heuristic rules to each feature
4. Calculate risk level based on feature combination
5. Generate explanation: "This might be interpreted as X because..."
6. Suggest alternatives: "You could say Y instead to avoid that"
7. You decide: Send as-is, use suggestion, or cancel

## 🏗️ Architecture

### Core Components

**Skill Prompt Module**
- Heuristic analyzer: Extracts linguistic features from text
- Rule engine: Applies deterministic rules to features
- Suggestion generator: Creates alternative phrasings based on detected patterns
- Risk calculator: Combines feature scores into overall risk level

**Interface Module**
- Chat-based interface: Works within any AI chat platform
- Custom instructions integration: Can be added as a system prompt
- API-ready format: Structured output for third-party integrations

**Configuration Module**
- Rule customization: Users can adjust sensitivity levels
- Context selection: Relationship, workplace, casual, formal
- Language support: Multilingual heuristic rules

## 📊 Example Scenarios

### Scenario 1: Fear of Abandonment

**What you write:**
"Death is one of the most constant ways of regretting [in the context of you leaving]."

**Your intention:** Express how deep your fear of abandonment is, using the most absolute concept you know (permanence/death).

**How neurotypical systems interpret it:**
"This is a suicide threat! This is emotional blackmail!"

**What Shieldsel tells you:**

⚠️ **HIGH RISK OF MISINTERPRETATION**

**YOUR INTENTION (inferred):**
You want to express deep fear of abandonment and how irreversible it would feel.

**WHY IT WILL BE MISINTERPRETED:**
Mentioning "death" in relationship contexts triggers crisis alarms in neurotypical systems. They won't hear your fear; they'll only hear the word "death" and react with panic protocols.

**ALTERNATIVES (same intention, safer expression):**

**Option A (Direct vulnerability):**
"I'm really scared you'll leave and that I'm not enough for you. That creates huge anxiety and I feel overwhelmed."

**Option B (Logical without extreme words):**
"For me, the fear of this ending feels irreversible and very painful. I need to know we're okay and that I'm not a burden."

**Option C (Asking for help without drama):**
"Sometimes my brain connects the fear of losing someone with very dark and permanent thoughts. I don't want to scare you, I just need you to know that I struggle a lot with that fear."

**[Send as-is (Not recommended)] [Copy option] [Cancel]**

### Scenario 2: Logical Argument

**What you write:**
"You're always wrong about this. I've told you 100 times and you never listen."

**Your intention:** Express frustration that your point hasn't been understood despite multiple attempts.

**How neurotypical systems interpret it:**
"This person is attacking me and making me feel stupid."

**What Shieldsel tells you:**

⚠️ **MEDIUM RISK OF MISINTERPRETATION**

**YOUR INTENTION (inferred):**
You want to express that you've tried to communicate something important and feel unheard.

**WHY IT WILL BE MISINTERPRETED:**
"Always" and "never" are absolutes that neurotypical systems interpret as character attacks rather than specific complaints. "100 times" is hyperbole that reduces credibility.

**ALTERNATIVES (same intention, safer expression):**

**Option A (Specific):**
"I've tried to explain this three times now, and I feel like my point isn't getting through. Can we talk about why?"

**Option B (Vulnerable):**
"When I repeat myself and don't feel heard, I get frustrated. I really need you to understand this."

**Option C (Question-based):**
"I've mentioned this before and it seems like we're not on the same page. What's your understanding of what I'm trying to say?"

**[Send as-is (Not recommended)] [Copy option] [Cancel]**

## 🚀 Installation

### Using as a Skill Prompt

1. Copy the Shieldsel skill prompt from the repository
2. Paste it into your preferred AI chat platform's custom instructions or system prompt
3. Start sending messages for analysis
4. Receive structured feedback with risk levels and alternatives

### Integration Options

**Direct Chat Usage**
- Use the skill prompt directly in any AI chat interface
- Send your message drafts for analysis before sending them

**Custom Instructions**
- Add Shieldsel to your AI assistant's custom instructions
- Enable automatic analysis of outgoing messages

**API-Ready Format**
- The skill prompt outputs structured data
- Can be integrated with messaging platforms via their APIs

## 🤝 Contributing

We need YOUR help to refine the heuristic rules.

### How to Contribute

**Add new heuristic rules:** Found a linguistic pattern that was misinterpreted? Submit it with the linguistic feature it represents.

**Improve alternatives:** Suggest better ways to rephrase triggers while preserving intention.

**Test and report bugs:** Help us make the heuristic engine more robust.

**Translate rules:** Help us make the heuristic patterns work across languages.

### What We're Looking For

- Real examples of misinterpretations (anonymized)
- Linguistic patterns from different cultures/languages
- Alternative phrasings that preserve intention while reducing risk
- Edge cases where the heuristic rules fail

## 📜 Philosophy

### What Shieldsel Is

✅ A translator between neurodivergent logic and neurotypical expectations  
✅ A protective shield against unfair labels and misinterpretations  
✅ A tool that respects your autonomy (you always decide what to send)  
✅ A community-driven project to make communication safer for everyone  
✅ A system based on universal linguistic principles  

## 🎓 The Science Behind It

Shieldsel is based on:

**Double Empathy Problem (Milton, 2012):** Miscommunication happens because both sides have different "operating systems," not because one is broken.

**Pragmatics in Linguistics:** How context and social norms affect meaning beyond literal words.

**Speech Act Theory:** How utterances perform actions (threats, promises, requests) beyond their literal content.

**Cognitive Linguistics:** How absolute language, conditionals, and extreme consequences trigger specific cognitive responses.

## 📄 License

MIT License - Free for everyone, forever.

## 🙏 Acknowledgments

Built by and for neurodivergent people who are tired of being misunderstood.

Special thanks to:
- Every person who shared their story of being labeled "manipulative" for just being themselves
- The open source community that believes technology should serve humans, not the other way around

---

**Remember: Your brain is not broken. The translation layer just needs an update.**
