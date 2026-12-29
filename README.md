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

### 5. Represent valid learning paths

A path from foundations to a target objective must respect its prerequisite edges. Several independent objectives can occupy the same position in a partial ordering; the graph does not prescribe a single fixed course sequence.

The graph supplies dependency information, not a decision about when an individual learner may begin an objective. Use [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check) to discover and verify those dependencies when building the graph.

### 6. Keep knowledge structure separate from individual progress

The graph describes shared learning dependencies. Individual progress describes how well a particular learner has demonstrated or retained each objective. Keep scheduling, memory estimates and mastery thresholds outside the shared graph. The [OSBLP learning progression policy](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform/blob/main/docs/learning-progression.md) defines how the application uses the graph and individual evidence to select new learning material.

## Visual layout

![Example dependency map with three topic areas, top-to-bottom paths, branching and a cross-area dependency](docs/graph-layout.svg)

A knowledge graph should be easy to navigate at a glance, not just structurally correct. Use a grouped, directional map as the default visual reference.

- **Group related concepts into lanes or regions.** Use clear area headings and restrained background tints. A group is navigation and organization, not a prerequisite.
- **Lay out dependencies from top to bottom.** Place foundational concepts first and dependent objectives below them. Allow paths to branch and merge rather than forcing everything into a single chain.
- **Make nodes easy to recognize.** Use compact visual markers, short labels and consistent spacing. Optional simple concept icons can improve recognition without replacing text.
- **Show the direction of every required edge.** Keep lines unobtrusive, avoid crossings where possible, and distinguish cross-area links visually without changing their meaning.
- **Keep the overview readable.** For larger graphs, support pan and zoom, search and jumping to a topic area. Selecting a node can highlight its prerequisites and downstream connections while dimming unrelated edges. Offer a focused path view and an accessible list or text alternative.
- **Separate presentation from meaning.** Position, color, group membership and transient selection do not create dependencies. Personal progress and availability can be displayed as an optional overlay, but do not change the underlying graph. Never rely on color alone to communicate a meaningful state.

The illustration uses abstract nodes and demonstrates a reusable layout, not a prescribed subject or curriculum.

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
- Are foundational ideas represented before their first use?
- Are graph references valid and required edges acyclic?
- Can a learner follow an entire path without encountering an untaught concept?
- Does the graph support multiple valid learning paths?
- Is the learner's progress kept separate from the knowledge structure?


## Related guides

- [Learn Factory](https://github.com/JohannesKnecht/learn_factory): Lesson and course design.
- [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check): Verification of required prior knowledge.
- [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation): Atomic recall cards and answer formulation.
- [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform): Learning platform.
