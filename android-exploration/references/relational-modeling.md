# Map domain behavior to a relational model and Room

## Decide which facts need durable local storage

Start from the agreed use cases. For each fact, identify its owner, identity, lifetime, cardinality and access pattern. Distinguish durable business state, cached remote data and transient UI state. Explain what should survive process death, restart and loss of connectivity when relevant. If the slice uses a local relational database, produce the following analysis in the architecture document before defining DAO implementations.

1. **Write candidate relations and business dependencies.** List attributes, natural and surrogate candidate keys, foreign keys, required/optional values and uniqueness constraints. Express functional dependencies as `determinant → dependent`. Confirm them from domain rules. A surrogate ID does not erase other candidate keys or dependencies.
2. **Verify normalization through at least 3NF.** At 1NF give every row an identity and each attribute a single value in its intended domain. Replace repeating groups or lists of related IDs with relations. At 2NF check that each non-prime attribute depends on the whole of every candidate key. At 3NF check each nontrivial dependency `X → A`: X must be a superkey or A must belong to some candidate key. Identify partial and transitive dependencies and demonstrate the decomposition that removes violations. [Relational normalization](https://cs.wellesley.edu/~cs304flask/readings/normalization/formalism.html)
3. **Show that decomposition preserves meaning.** State how joins reconstruct the original facts without spurious rows and where each functional dependency is enforced. Identify nullable relationships, empty memberships and constraints that need an atomic application operation or authoritative server check. Rehearse an insert, update and delete for the real workload. Document an existing denormalization or proposed optimization separately from the normalized design, including the anomaly, justification and consistency tests.
4. **Map to the physical schema and DAO contracts.** For each Room entity, name its table, columns, primary and foreign keys, unique constraints, indices justified by queries and update/delete behavior. Include junctions and projections when needed. Tie every DAO query or command to a use case. Specify result shape, cardinality, observed versus one-shot access, transaction boundary, expected rows affected, conflict result and mapping to a domain object. Plan schema versioning, migrations and preservation of existing data. [Room DAO guidance](https://developer.android.com/training/data-storage/room/accessing-data)
5. **Define evidence.** A pure JVM use-case test can prove policy. A real Room database test exercises SQL, constraints, uniqueness, transaction rollback and observed updates. If an existing schema changes, include an upgrade test with representative old rows and verify the new relationships. Record these as planned until executed.

## Worked normalization and DAO example

Assume a project can have many members, each person has one display name and each membership has one role in that project. Project titles and display names need not be unique. Begin with `MembershipDetail(projectId, personId, projectTitle, personName, roleCode, roleName)`. Its candidate key is `(projectId, personId)`. The agreed dependencies are `projectId → projectTitle`, `personId → personName`, `(projectId, personId) → roleCode`, and `roleCode → roleName`. The first two are partial dependencies and repeating the role label creates a transitive dependency.

| 3NF relation | Keys and constraints | Fact owned here |
| --- | --- | --- |
| Project(projectId, title) | PK projectId | The project title |
| Person(personId, displayName) | PK personId | The person's current display name |
| Role(roleCode, name) | PK roleCode | The label for a role |
| Membership(projectId, personId, roleCode) | Composite PK (projectId, personId), three required FKs | The single current role of this member in this project |

Each stated determinant is a key in its resulting relation. Joining Membership to each parent on its referenced unique key recovers each membership's original facts exactly once. Each dependency can be enforced in the relation that owns it. Renaming a role now changes one row. Projects with no members still exist independently and can be retrieved with a separate query or a left join. If the product permits simultaneous roles or historical display-name snapshots, revisit the keys and dependencies.

For a “change member role” slice, the repository accepts domain IDs. A local adapter calls a DAO update keyed by project/person and, if required, the expected previous role. Specify a success result for a matched row and a missing/conflicting result for a failed precondition. If both the role and an audit record must be saved locally, use one transaction. A read DAO can expose the joined membership projection as a Flow. Test duplicate membership rejection, an unknown role, rollback and the visible role after a successful write. Identify the authority separately when a remote service can also change membership.
