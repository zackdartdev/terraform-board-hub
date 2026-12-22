# Agents

<p align="center"><img alt="The agents section of the landing page, showing Hatzo researching a question from several angles" src="images/agents.png" width="760"></p>

Five agents, each named after a figure from samurai history. The split isn't decoration. A narrow role with a short instruction gives steadier results than one assistant told to be good at everything, and it matters even more with small local models.

| Agent | Role | Ask for | Inspired by |
| --- | --- | --- | --- |
| **Hatzo** | Research | Comparisons, sources, risks | Hattori Hanzō |
| **Damune** | Architecture | Diagrams, trade-offs, bottlenecks | Date Masamune |
| **Onaga** | Strategy | Goals, priorities, what to cut | Oda Nobunaga |
| **Sayuki** | Execution | Tasks, deadlines, a week that fits | Sanada Yukimura |
| **Tomoze** | Creative | Campaigns, copy, art direction | Tomoe Gozen |

Hatzo and Sayuki are on the free plan. All five are on Samurai.

## Agents propose, you approve

When an answer includes a change, it shows up as a card with the exact tasks, events or entries. Nothing is written to the hub until you accept it.

We chose this over full autonomy because the errors aren't equal. Approving a good suggestion costs one click. Finding thirty wrong tasks mixed with your real ones costs an afternoon.

An agent can propose tasks, moves on the board, events, finance entries, goals, notes and architecture diagrams. It can't delete anything.

## Without a model

With no key and no local model, the hub still answers what rules can answer: it splits notes, plans the day, reads tables and searches documents. Open conversation needs a model.

## Skills inside the app

The *Skills* screen lists procedures the agents follow, such as splitting an objective into deliveries of two days or less. The hub adapts the same skill to the format each model family follows best.

These are different from the [`terraform-hub` skill](../skills/terraform-hub/SKILL.md) in this repository, which teaches **outside** AI tools to use the hub.
