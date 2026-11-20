## Definition of Ready (DoR)
A User Story is Ready for implementation when:

1. The story is written in the format: “As a [role], I want [goal], so that [benefit].”
1. The goal and expected benefit are clearly understandable.
1. Acceptance Criteria describe observable and testable results.
1. A Developer, Requirements Engineer, and Tester agree on the scope.
1. Story type, Epic, priority, Story Points, milestone, and suggested owner are defined.
1. Required dependencies or related issues are identified and available.
1. Existing or required assets, templates, interfaces, and documentation are known.
1. The story can be implemented and reviewed within one sprint.
1. Technical feasibility and the main implementation approach have been discussed.
1. Test cases or test scenarios can be derived from the Acceptance Criteria.
US-1.1 example
US-1.1 is Ready because:

The role, goal, benefit, and acceptance criteria are specified.
The required metadata and module location are clear.
It is known that a template or generator must be created.
The scope, priority, Epic, and Story Points are assigned.


## Definition of Done (DoD)
A User Story is Done when:

1. The implementation satisfies every Acceptance Criterion.
1. The implementation is complete for the relevant Epic and Sprint.
1. The code follows the repository conventions and has been reviewed by another member of the team.
1. The documentation is updated when functionality or usage changes.
1. Generated files and personal data are not committed unless required.
1. Required source files, dependencies, and configuration are committed to Git.
1. No known high-priority defects remain in the implemented scope.
1. The Pull Request is merged into the default branch.
1. The Requirements Engineer confirms that the implementation meets the Acceptance Criteria.
1. The implemented feature has been demonstrated to the team.
US-1.1 example
US-1.1 is Done when:

A user can create a Markdown module using a template or generator.
The module is saved in [Modules](vscode-file://vscode-app/usr/share/code/resources/app/out/vs/code/electron-browser/workbench/workbench.html).
The module frontmatter contains title, author, version, and tags.
Repeated fields and missing required values are handled correctly.
The documentation explains how to create a module.
The implementation is merged and the Acceptance Criteria are confirmed.


