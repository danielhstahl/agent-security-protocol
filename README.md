# AI Agent Security Protocol

This repository lists the different levels of agent security.

## Purpose

To provide a common language for the different security maturity levels that an agent harness may achieve.  This is a taxonomy.  It is not intended to be opinionated on the correct level of security.  Different use cases require differing levels of security.  This protocol is NOT for LLM providers themselves.

## Assumptions

* Consumers of AI need not worry about LLM inputs/outputs.  While privacy concerns are valid, that is a matter of security/trust that consumers have with LLM providers, not with the LLM itself.  LLM providers obviously do have to worry about outputs, but this protocol is not for them.
* Consumers of AI need to worry about what agents do with the LLM output.  Action taken is where the security risk resides.
* AI will always circumvent non-deterministic guardrails.  Pace day-zero exploitable vulnerabilites (a real concern!) the way to secure agents is via deterministic boundaries.  You cannot prompt agents to be secure.

## Levels

### Level 0: Agent running directly on workstation

This is the "default" use of coding agents such as Claude Code.  The agent runs as the "user".  As the user typically has broad access to the workstation, the agent is likewise able to effect large-scale changes at lightning speed.  Deterministic hooks to request human approval for most actions is necessary to safeguard the system.  However, humans can quickly become ennured to the constant "approving" and approve a destructive command.

Risks:
* Deletion of files
* Discovery and exploitation of keys (such as Github keys or PATs).
* Context pollution/prompt injection from outside sources

### Level 0.5: Agent running directly on workstation without access to its own code

One overlooked risk is that an agent written in a non-compiled languages such as Python or Node can directly manipulate its own source code, leading to potentially problematic behavior on the next execution of the agent.  Level 0.5 prevents this either through use of a compiled language (Rust/C++) or by locking down access to the agent code at the file/OS level.

### Level 1: Agent only has access to a subset of the disk
The Agent can only manipulate files in a certain directory.  This can be done through OS file-level permissions or through running an Agent in a container and mounting a directory into it.  This minimizes the risk of file deletion and credential discovery.

Remaining risks:
* Exploitation of anything in context
* Prompt injection

### Level 2: Level 1 + Agent has no direct access to bash/code tools
An Agent with bash is incredibly powerful.  This makes it useful but it also makes it dangerous.  Level 2 blocks the Agent from directly calling any bash or code command.  All access goes through a separate process (eg, a code MCP).  This constrains the attack surface and ensures that only "blessed" commands are run.

Remaining risks:
* While still prone to prompt injection, the attack surface is seriously constrained

### Level 3:  Level 2 + Agent has no direct internet access
An isolated Agent is much less prone to prompt injection (untrusted internet sites) or to exfiltration if a malicous prompt is brought into context.  The Agent may still have indirect internet access through (eg) a code MCP that has access to pypi or npm but would not be able to directly download and execute that code.  An Agent could also proxy through a web-search or email MCP.  Credentials to any external service is stored in the Proxy or MCP rather than accessible by the Agent.

Remaining risks:
* Such an agent is exploitable by undiscovered/unpatched vulnerabilities
