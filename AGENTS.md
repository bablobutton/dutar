AI coding agents should keep things simple and only do simplest and minimal incremental changes.
When making a change, it's best to consider whether the desired result can be achieved by removing code instead of adding new code.
But removing code at the cost of adding indirection and abstractions is not always worth it. Inlining is fine unless abstracting common functionality really makes sense.
AI agents should not add any inline comments.
Also don't be afraid to break DB schema drastically. We don't have any users. But even if we did we do have migration mechanism.
