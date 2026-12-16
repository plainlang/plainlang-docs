---
sidebar_position: 10
title: Glossary
---

# Glossary

This page defines key terms used in ∗∗∗plain and serves as a quick reference while reading the ∗∗∗plain documentation.

<span id="acceptance-scenario"></span>
**Acceptance scenario** is a scenario in the `***acceptance tests***` section of a test plain file. It covers an edge case of the functionality, or something learned from running the software in production: invalid parameters, wrong or missing authentication, missing data.

<span id="acceptance-test"></span>
**Acceptance test** is generated test code that implements one acceptance scenario. It is generated after the conformance tests of its functionality pass.

<span id="base-module"></span>
**Base module** is a root module that another root module builds on. The base modules of a root module are listed in the `base:` section of its frontmatter and get regenerated before it. A base module contains functional specs and can make its concepts visible to the modules built on it with `exported_concepts:`. See [Modules](./modules#base-section).

<span id="concept"></span>
**Concept** is a domain entity, artifact, or shared reference that other requirements can point to. In ∗∗∗plain the concepts should be expressed using [:Concept: notation](./definitions/concept-notation).

<span id="conformance-scenario"></span>
**Conformance scenario** is a scenario in the `***conformance tests***` section of a test plain file. It is a core test of the functionality: a check that the functionality is properly implemented, on the main path, with valid parameters, the expected caller and the data present.

<span id="conformance-tests"></span>
**Conformance tests** are generated from the conformance scenarios of a functionality, one test per scenario. They check whether the implementation matches the specification. A functionality is considered regenerated only when all of its test scenarios pass.

<span id="definitions"></span>
**Definitions** declare named concepts that the rest of the specification can refer to. Definitions are the shared domain model and vocabulary for the specification.

<span id="durable-system-knowledge"></span>
**Durable system knowledge** is everything about a software system that must survive so that the system can be safely rebuilt: the specifications that state what the software must do, the tests that any implementation must pass, and the decisions that define how the system is shaped. It is what a [regenerative software](/regenerative-software) system is regenerated from. In ∗∗∗plain it is captured in functional specs, test scenarios, and implementation reqs.

<span id="func-id"></span>
**Func-id** is the name of one functionality. It is written as a `# func-id` heading in the `***functional specs***` section: lowercase letters, digits and hyphens, unique in the module. Where the module is needed it is written as `<module>:<func-id>`. A func-id does not have to describe the functionality, and it stays the same for as long as the functionality exists.

<span id="functional-specs"></span>
**Functional specs** describe what the software must do. These are the behavioral requirements of the system.

<span id="implementation-reqs"></span>
**Implementation reqs** describe how the software should be implemented or constrained. These are non-functional requirements and implementation constraints such as language, framework, file naming, architecture, or coding rules.

<span id="import-module"></span>
**Import module** is a module that provides shared definitions, implementation reqs, and test reqs to other modules. It is listed in the `imports:` section of their frontmatter. An import module never contains functional specs or a `base:` section, and with `required_concepts:` it can require the modules that import it to define some concepts. See [Modules](./modules#imports-section).

<span id="regeneration"></span>
<span id="renderer"></span>
**Regeneration** is the creation of working software from a ∗∗∗plain specification. It is done by an agent or by a regeneration engine.

<span id="scenario"></span>
**Scenario** is one test case written as text in a test plain file. It starts with a `# scenario-id` heading and continues with free text that says what is done and what result is expected. Scenarios are written by the developer or by a coding agent. They are never written during regeneration.

<span id="test-plain-file"></span>
**Test plain file** is a `.plain` file that holds the scenarios of one functionality. The frontmatter fields `module` and `func_id` bind it to that functionality. It has a `***conformance tests***` section and an `***acceptance tests***` section. By convention it lives at `tests/<module>/<func-id>.plain`.

<span id="test-reqs"></span>
**Test reqs** describe how conformance tests should be generated, structured, and executed. What the tests check comes from the scenarios, not from here. These are testing constraints for the spec-compliance test suite, not requirements for the implementation code itself.

<span id="unittests"></span>
**Unit tests** are automatically generated during regeneration to verify individual parts of the implementation code. These are the fine-grained tests for functions, classes, or modules.
