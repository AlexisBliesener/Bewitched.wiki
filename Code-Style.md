# Code Style & Development Standards

## Table of Contents

1. [Architecture](#1-architecture)
   - [1.1 MVVM in Unity](#11-mvvm-in-unity)
   - [1.2 SOLID Principles](#12-solid-principles)
   - [1.3 Common Design Patterns](#13-common-design-patterns)
2. [Code Style](#2-code-style)
   - [2.1 Naming Conventions](#21-naming-conventions)
   - [2.2 Folder & File Organization](#22-folder--file-organization)
3. [Commenting & Documentation](#3-commenting--documentation)
   - [3.1 Inline Comments](#31-comments)
   - [3.2 XML Documentation](#32-xml-documentation)
   - [3.3 External Documentation](#33-external-documentation)
4. [Unit Testing](#4-unit-testing)
   - [4.1 Test Tools & Structure](#41-test-tools--structure)
   - [4.2 Test Coverage Goals](#42-test-coverage-goals)
5. [JSON Data Handling](#5-json-data-handling)
   - [5.1 Serialization/Deserialization](#51-serializationdeserialization)
   - [5.2 Schema Management](#52-schema-management)
6. [Scene, Prefab, and Asset Management](#6-scene,-prefab,-and-asset-management)
7. [Input Handling](#7-Input-Handling)
8. [Performance & Optimization](#8-Performance-&-Optimization)

---

## 1. Architecture

### 1.1 MVVM in Unity

- **Model**: Game data and business logic.
- **ViewModel**: Middle layer (non-MonoBehaviour); handles logic and communicates with View.
- **View**: MonoBehaviour scripts/UI components. No business logic.

**Tips**:
- Views only observe and interact via ViewModels.
- Use events or UniRx for change notification.
- Minimize coupling between View and Model.

---

### 1.2 SOLID Principles

| Principle | Unity Example |
|----------|----------------|
| **S** - Single Responsibility | A class should have only one reason to change, meaning it should have only one responsibility. |
| **O** - Open/Closed | Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. This means you should be able to add new functionality without altering existing code.|
| **L** - Liskov Substitution | Subtypes should be substitutable for their base types without altering the correctness of the program. In simpler terms, if a class B extends class A, you should be able to use an instance of B wherever you would use an instance of A without breaking anything.|
| **I** - Interface Segregation | Clients should not be forced to depend on interfaces they do not use. This means breaking down large interfaces into smaller, more specific ones.|
| **D** - Dependency Inversion | High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details; details should depend on abstractions. This promotes loose coupling between different parts of the system.. |

---

### 1.3 Design Patterns

We actively incorporate **common design patterns** during design time to improve code clarity, maintainability, and scalability. These patterns are not to be applied blindly but chosen based on context, with the goal of reducing coupling, increasing reusability, and improving testability.

**Guidelines:**

- During planning or task breakdown, developers should **identify opportunities** to apply well-known patterns.
- Discuss pattern usage during **team design sessions**.
- Choose patterns that reduce code duplication and isolate system responsibilities.

**Focus:**
- Prioritize **clean, structured code** that separates concerns.
- Avoid overengineering, only apply patterns where they genuinely add value.
- Document where a design pattern is used with a comment or doc summary if it improves clarity for the team.
---

## 2. Code Style

### 2.1 Naming Conventions

| Item         | Style         | Example               |
|--------------|---------------|------------------------|
| Classes      | PascalCase     | `EnemySpawner`         |
| Methods      | PascalCase     | `TakeDamage()`         |
| Variables    | camelCase      | `enemyCount`           |
| Constants    | ALL_CAPS       | `MAX_HEALTH`           |
| Interfaces   | I + PascalCase | `IInteractable`        |
| Enums        | PascalCase     | `GameState`            |

---

### 2.2 Folder & File Organization

Organize code and assets by **feature**, not by type. This improves project scalability, navigation, and modularity.

---

## 3. Commenting & Documentation

### 3.1 Comments

#### Inline 
- Use inline comments **regularly** to clarify complex or non-obvious code logic.
- Use comments to explain *why* something is done, not just *what* is done.

#### Variable Tooltips

- Provide descriptive tooltips or summary comments for every variable, especially public fields or serialized private fields exposed in the Inspector.


### 3.2 XML Documentation

- Use triple-slash comments `///` to document **public methods, classes, properties, and interfaces**.
- Provide clear summaries describing the purpose and behavior of the member.
- Include descriptions for method parameters, return values, exceptions thrown, and any important remarks or usage notes.

### 3.3 External Documentation

- Maintain **system design documents** for major systems and features to provide high-level overviews and architectural decisions.
- These docs should include:

  - System responsibilities and boundaries  
  - Key workflows and data flow diagrams  
  - Design rationale and chosen patterns  
  - Integration points with other systems  
  - Known limitations or future improvement areas  

- Store design docs in the wiki system design docs section.
- Keep documentation up to date alongside code changes to ensure accuracy and usefulness.

## 4. Unit Testing
### 4.1 Test Tools & Structure
- Use the **Unity Test Framework** (which is NUnit-compatible) for writing and running unit tests.
- Organize tests under the `/Assets/Tests/` directory within your Unity project to keep them separate from production code.
- Write clear, focused test cases that verify one behavior or scenario per test method.
- Use meaningful test names that describe the expected behavior, e.g., `PlayerHealth_ReducesOnDamage`.

### 4.2 Test Coverage Goals
- Aim to have **unit tests covering every function**
- Prioritize testing of:
  - **ViewModels**: since they contain core presentation and interaction logic.
  - **Game systems**: such as health, inventory, AI, and progression.
  - **Services**: including data management, networking, and audio.
- Use mocking frameworks like **Moq** or **NSubstitute** to isolate dependencies and test components in isolation.
- Focus on testing behavior and edge cases rather than implementation details.
- Strive for a minimum of **80% coverage** on non-UI logic to ensure robustness.
- Continuously run tests in CI pipelines to catch regressions early.

## 5. JSON Data Handling
### 5.1 Serialization/Deserialization
- Use **Unity's JsonUtility** 
- Ensure to handle errors during serialization/deserialization to avoid runtime crashes.

### 5.2 Schema Management

- Store all JSON schema files and related validation resources in the `/Assets/Schemas/` directory to keep them organized and easily accessible.
- Include a **version field** in every JSON data object to track schema evolution.
- Perform schema validation at load time when feasible to ensure data integrity and catch malformed or outdated data early.
- Use validation results to provide meaningful error messages or fallback behavior, improving robustness.

## 6. Scene, Prefab, and Asset Management

- Use a consistent folder structure for scenes and assets:
- Prefix prefab names by category: `UI_HealthBar`, `Enemy_Goblin`, `Weapon_Sword`
- Use one root GameObject per prefab (`[PrefabName]_Root`) to simplify nesting and hierarchy management.
- Keep scene hierarchy organized using empty "section" GameObjects (e.g., `== UI ==`, `== Environment ==`).

## 7. Input Handling

- Use Unity's **Input System Package** for flexibility across platforms.
- Abstract input behind a service or manager (`IInputService`) for testability.
- Use input action maps by context (e.g., `Gameplay`, `UI`, `Menu`).
- Avoid querying `Input.GetKey` directly in gameplay scripts, use event-based input instead.

## 8. Performance & Optimization

- Pool objects that are created/destroyed frequently (bullets, VFX).
- Avoid `FindObjectOfType`, `GetComponentInChildren`, or `Resources.Load` in Update/loops.
- Minimize per-frame allocations to reduce GC.




