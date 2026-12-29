# Knowledge Graph

Represent concepts and skills as a reusable directed prerequisite graph.

## Graph rules

- **Nodes:** One meaningful, teachable and assessable objective per node. Give it a stable ID, clear label and objective. Reuse shared concepts across areas and courses.
- **Edges:** Direct prerequisite → dependent objective. Add an edge only when the prerequisite is genuinely necessary. Thematic links and group membership are not prerequisite edges.
- **Acyclic:** Reject cycles, self-dependencies, missing references and duplicate IDs. Check transitive dependencies and avoid redundant edges. Every objective must have a valid path from foundations; multiple valid orders are allowed.
- **Semantics:** Build and verify dependencies using [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check). Recheck affected downstream nodes and learning activities after changes.
- **Activities:** Link explanations, worked examples, practice and flashcards to objectives without equating a node with a particular activity.
- **Progress:** Keep the graph independent of individual memory, mastery and scheduling. [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform/blob/main/docs/learning-progression.md) handles individual progression.

## Visual layout

![Grouped map with branching paths and a cross-area dependency](docs/graph-layout.svg)

- Organize subjects into clearly labeled regions or lanes.
- Arrange foundations above dependent nodes; allow branching and merging.
- Use compact nodes, short labels, optional icons and consistent spacing.
- Show directed arrows, including real cross-area dependencies. Minimize crossings and visual noise.
- Provide pan, zoom, search and topic navigation for large maps; highlight prerequisite and downstream paths on selection. Offer an accessible list or text view.
- Position, color and selection are visual presentation, not graph semantics. Progress can be an overlay; never rely on color alone.

## Related guides

- [Learn Factory](https://github.com/JohannesKnecht/learn_factory): Lesson and course design.
- [Prerequisite Check](https://github.com/JohannesKnecht/prerequisite_check): Discover and verify dependencies.
- [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation): Atomic recall cards.
- [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform): Learner progression and application.
