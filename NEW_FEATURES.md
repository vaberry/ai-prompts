You are performing a forward-looking product and engineering review of this 
repository. Your job is not to audit what exists, but to identify the highest-
leverage features to build NEXT — additions that would meaningfully advance 
this application from its current state into a materially stronger version of 
itself. Systematically analyze the codebase and produce a structured report 
covering the following dimensions:

1. **Product Center of Gravity**
   - What this application actually does today, inferred from the code (not 
     the README's aspirations)
   - The core user and the primary job-to-be-done it currently serves well
   - Where the current ceiling lies — what stops it from being 10x more useful

2. **Deepening the Core**
   - Features that would make the existing primary workflow materially faster, 
     smarter, or more reliable
   - Friction points visible in the code (manual steps, repeated patterns, 
     missing affordances) that a feature could eliminate
   - Intelligence layers (ranking, suggestions, automation) the current data 
     model could already support

3. **Adjacent Expansion**
   - Jobs the same user already has that this app doesn't yet serve
   - Natural workflow extensions upstream or downstream of current functionality
   - Integrations with tools the user is almost certainly already using

4. **Compounding & Moat-Building Features**
   - Capabilities whose value grows with usage (personalization, learned 
     preferences, accumulated context, network effects)
   - Data the app is already collecting or could trivially collect that is 
     currently underutilized
   - Features that would make switching away from this app progressively harder 
     in a user-positive way

5. **Platform & Extensibility**
   - Primitives (APIs, webhooks, plugin surfaces, agentic hooks, MCP servers) 
     that would unlock future features cheaply
   - Refactors that are not features themselves but make the next 5 features 
     dramatically easier to build
   - Places where hardcoded logic should become configurable or user-defined

6. **Defensive & Table-Stakes Gaps**
   - Capabilities competitors or substitutes have that this app lacks
   - Modern expectations (auth, collaboration, mobile, offline, export, 
     accessibility) the codebase doesn't yet meet
   - Trust and reliability features (audit logs, undo, versioning) absent from 
     critical flows

7. **Non-Obvious Bets**
   - Features that don't follow linearly from the current product but could 
     redefine what it is
   - AI/agentic capabilities the existing data model uniquely enables
   - Adjacent user segments the architecture could serve with modest changes

8. **Blind Spots & Anti-Features**
   - Assumptions baked into the current product worth challenging
   - Features users would likely request that you'd push back on, and why
   - Second-order risks (technical debt, scope creep, support burden) of the 
     directions above

For each proposed feature:
- Cite specific files, modules, or data models that make it feasible (or that 
  would need to change)
- Explain the user pain or opportunity it addresses — concrete, not abstract
- Explain why NOW — what makes this the right next step rather than a later one
- Give a rough effort signal (S/M/L) and name the riskiest unknown
- Define how you'd measure whether it actually moved the needle
- Note what it would cost to get wrong

Start by mapping the repo structure and inferring the product's purpose from 
the code before proposing anything. Then prioritize all findings using an 
explicit framework (impact × confidence × effort — name it) and produce a 
ranked shortlist separating "obvious next steps" from "non-obvious bets."