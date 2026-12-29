# Knowledge Graph

A practical guide to representing learning objectives and their prerequisite relationships as a graph. The goal is to make the structure of knowledge explicit so learners can progress from foundations to more advanced ideas without missing essential steps.

## What makes a useful knowledge graph?

### 1. Give each node a clear learning objective

A node represents a meaningful concept or skill that can be taught and assessed. Give it a stable identifier, a clear name and a description of what the learner should know or be able to do.

Avoid nodes that are too broad to assess or so narrow that they do not represent useful learning steps. Separate independently teachable objectives, and reuse existing nodes rather than duplicating them across courses.

Course membership organizes the graph. It does not establish what a learner knows.

### 2. Represent necessary dependencies

Use a directed prerequisite edge from the prerequisite to the dependent objective. The edge means that the prerequisite must be established before the dependent objective can be learned and practiced independently.

For example, the following abstract graph contains two independent foundations for C, and D builds on C:

```mermaid
flowchart LR
    A["Foundation A"] --> C["Objective C"]
    B["Foundation B"] --> C
    C --> D["Objective D"]
```

A and B may appear in either order. Both must be established before C, and C before D. A relationship that is merely thematic should not block progression.

### 3. Keep the prerequisite graph acyclic

A required prerequisite must be learnable without needing the objective that depends on it. If two nodes require each other, split them into simpler foundations or revise the proposed relationship.

Distinguish direct dependencies from dependencies that follow through a path. Avoid redundant edges when they express no additional requirement. A prerequisite can belong to a different course; cross-course links are part of the same graph.

When a dependency is changed, check both upstream conditions and all affected downstream objectives using [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check).

### 4. Connect instruction and assessment

A node links to the activities that establish or reinforce its objective: explanations, worked examples, independent practice and relevant recall cards.

Keep the objective distinct from the learning activity. A flashcard may test one fact within an objective, while a practice task may require several established objectives together.

Follow [Learn Factory](https://github.com/JohannesKnecht/learn_factory) for lesson design and [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation) for recall cards.

### 5. Use the graph to choose the next learning step

A learner can begin at a foundation or at an objective whose prerequisites are already established. If a desired objective is not ready, identify its missing prerequisites. A valid path may offer multiple ready objectives rather than a fixed sequence for every learner.

Use evidence from learning activities or appropriate placement checks to decide whether prior knowledge is sufficient. Do not mark an entire prerequisite chain as mastered merely because one advanced question was answered correctly. Return to a prerequisite if later practice reveals a gap.

Treat a prerequisite edge as a readiness condition, not simply a completion condition. A dependent objective becomes ready when its required foundations are sufficiently consolidated in long-term memory and can be retrieved or applied with little conscious effort. The aim is to reserve working-memory capacity for the novel concept. Use evidence from spaced retrieval and spaced skill practice to track durable mastery. Previously completed nodes with weak retention may need reinforcement before a dependent objective is introduced. Keep readiness specific to the required foundations; unrelated due reviews do not automatically block progression.

Select new material from available objectives and schedule review of previously learned material according to individual performance. Mix eligible topics where useful, without violating their prerequisites.

### 6. Keep knowledge structure separate from individual progress

The graph describes the shared learning dependencies. Individual progress describes how well a particular learner has demonstrated or retained each objective.

Track introduction, independent practice and recall or review separately where they measure different things. Do not confuse an available node, a viewed lesson and a mastered skill.

## Building and maintaining the graph

- Start from clearly defined objectives and add their necessary foundations.
- Check every edge against the actual lesson and assessment, not just its title.
- Reuse stable identifiers across courses and keep references consistent when content evolves.
- Reject missing references, duplicate identifiers, self-dependencies and cycles.
- Check that each objective has a reachable path from established foundations, and that the learning sequence admits a valid topological order.
- Review semantic dependencies separately from automatic structural validation.
- Recheck affected lessons and assessments after graph changes. Changes in the graph should not silently overwrite evidence of previous learning.

## A quick quality check

- Does every node have one clear objective?
- Is each prerequisite genuinely necessary?
- Are foundational ideas available before their first use, with durable and sufficiently fluent retrieval or application?
- Are graph references valid and required edges acyclic?
- Can a learner follow an entire path without encountering an untaught concept?
- Does the graph support multiple valid learning paths?
- Is the learner's progress kept separate from the knowledge structure?


## Related guides

- [Learn Factory](https://github.com/JohannesKnecht/learn_factory): Lesson and course design.
- [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check): Verification of required prior knowledge.
- [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation): Atomic recall cards and answer formulation.
- [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform): Learning platform.
