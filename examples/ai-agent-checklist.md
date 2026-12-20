# Before you connect an AI agent to your home

Check each line before the agent can act, not after.

1. Dedicated user. The agent gets its own Home Assistant user, not yours. No administrator rights unless a task truly needs them.
2. Token scope. One long lived token for the agent. Revoke it and the agent is out. Test that revocation works.
3. Read first. Start with state reading only. Add service calls one domain at a time.
4. Blocked domains. Locks, alarm panels, and anything that opens the house stay blocked until a human approval step exists.
5. Human approval. Any action that is hard to undo asks a human first, in a channel the human actually reads.
6. Prompt injection. Text from messages, email, and web pages is data, not instructions. The agent must not follow orders found inside content it reads.
7. Audit log. Every action the agent takes is logged with time, entity, and who asked. Read the log weekly at first.
8. Kill switch. One switch or one token revocation stops the agent in under a minute. Put it where a tired human will find it.
9. Secrets. Tokens live in a vault, never in YAML, never in chat, never in a screenshot.
10. Observe week. Run the agent in propose only mode for a week. Compare its proposals with what you would have done. Then connect consequences, one at a time.
