# Ansh Agrawal

**I build tools for AI agents and study how software fails.**

I'm a senior at TJHSST in Virginia. I like working on the parts of a system where a small decision changes what a user or an agent can do. Lately that's meant tool permissions in an MCP server, streaming between model APIs, and experiments on what models remember across a sequence of instructions.

[CTF writeups](https://spyduck007.github.io/ctf/) · [Published research](https://journals.gmu.edu/jssr/article/view/5364) · [Email me](mailto:hsna.agrawal@gmail.com)

## Start here

- **[Agent MCP](https://github.com/spyduck007/agent-mcp)** · A Python server that brings workspace access, shell commands, Git, and browser sessions under one MCP interface. I worked on tool permissions and how the server splits up those capabilities.
- **[DeepSeek API](https://github.com/spyduck007/deepseek-api)** · A FastAPI gateway that translates DeepSeek streaming responses into an OpenAI-style API. I worked on tool calling, streaming behavior, and conversation handling.
- **[Keyhold](https://github.com/spyduck007/Keyhold)** · An encrypted vault prototype with a macOS interface and CLI. The implementation includes password and USB key slots, key rotation, and recovery.

## ScavSite

I started **ScavSite**, a Django platform used by around **2,000 students** at my school for our scavenger hunt. I worked on it with another developer. Much of my work was on the participant experience, including live leaderboard updates and how students navigate the challenges.

## Research and CTFs

- **Vulnerability detection in C.** During a research internship at George Mason University, I helped reimplement and evaluate parts of VulBG, an existing model for vulnerability detection. Xiaokuan Zhang and I published our [replication study](https://journals.gmu.edu/jssr/article/view/5364). The [code](https://github.com/spyduck007/VulBG) is a fork of the original project.
- **How models track state.** In independent ML experiments, I compare how models track changes over several instructions and look at where errors start to pile up. I also study post-quantum cryptography.
- **Capture the flag.** I'm TJCSC vice president and help organize and write challenges for TJCTF. My teams have qualified for the DEF CON CTF Finals twice, in 2025 and 2026. I share [competition results and writeups](https://spyduck007.github.io/ctf/).

I'm open to paid, part-time remote engineering or research work during the school year.
