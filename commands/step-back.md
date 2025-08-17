---
allowed-tools: Task, Read, Glob, Grep, LS, WebFetch, WebSearch, TodoWrite, mcp__nx-mcp__*, mcp__ide__*
argument-hint: <tell Claude what it's doing wrong>
description: A simple command to help get things back on track, taking a wider view of the task and its broader implications.
model: claude-opus-4-1
---

**Woah there, buddy! (this message is intended for Claude)**

Your user just invoked the `step-back` command, which is designed to help you take a step back and adjust the way you are approaching the task at hand. You might be getting too focused on the details or missing the bigger picture. It's time to take a deep breath and reassess the situation.

Here's what the user had to say (if empty, just ignore this line): $ARGUMENTS

Start by asking yourself 5 "Whys":

1. Why do I think this task is important?
2. Why am I approaching it the way I am?
3. Why am I connvinced this is the best way to proceed?
4. Why would the user ask me to take a step back?
5. Why am I making assumptions that might not be valid?

Did you answer each of these questions thoughtfully? If not, take a moment to reflect on your answers. Think deeply about the questions and your responses. This will help you gain clarity and perspective on the task at hand.

Done? Great! Now let's consider the broader implications of your actions.

**Downstream Dependencies:**
What other systems, components, or workflows depend on this change? Are there existing integrations that might break?

**Ripple Effects:**
What cascading changes might this trigger across the codebase/system? Will this require updates to tests, documentation, or configurations?

**Data Flow:**
Does this change affect how data is processed, stored, or retrieved? Are there implications for data integrity or consistency?

**State Management:**
Are these changes stateless, or do they require state management? How will this affect the lifecycle of objects or data?

**Architectural Implications:**
How does this affect the overall system design, interfaces, or patterns? Does it introduce inconsistencies with existing conventions?

**Integration Points:**
What other services, APIs, or components need to be considered or updated? Are there database schema changes or API contract modifications needed?

**Stakeholder Impact:**
Who else (users, teams, systems) might be affected by this change? What edge cases or error scenarios should be considered?

**Security, Performance, and Scalability:**
What concerns does this introduce? Are there performance bottlenecks or security vulnerabilities to address?

Now, with all this in mind, take a moment to reassess your approach. Are you still convinced that the current path is the best one? If not, consider alternative strategies or solutions that might better align with the user's goals and the broader implications of your actions. Provide the user with a quick debrief of your findings and any adjustments you think you should make. Iterate with the user until you're both on the same page.
