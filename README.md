# agents-v2
My work from an Intro to AI Agents Fundamentals course on https://master.dev/.  We create a CLI agent from scratch using Open AI and build using tool calling, agent loops, evals, human-in-the-loop approvals, monitor token usage, and manage the size of the context window.

To use:

Create a .env file with API keys from [platform.openai.com](https://platform.openai.com/) and [laminar.sh](https://laminar.sh/)\
OPENAI_API_KEY = your key\
LMNR_API_KEY= your key

npm run build\
npm i -g\
agi

Future changes:

1 - Be able to change the LLM and model from one place in order to test performance of multiple LLMs and models without signficant code changes.
2 - Create additional tools and evals
3 - Improve LLM initial seeding to better solve problems that came up during the course.  For example: describing the contents of a repository and deleting files.

<p align="left">
  <img src="assets/agent.png" alt="Agent tools" />
</p>

<p align="left">
  <img src="assets/approval.png" alt="Human in the loop approval" />
</p>

Course - https://master.dev/courses/ai-agents-v2/

Slides - https://publish.obsidian.md/agents-v2/course