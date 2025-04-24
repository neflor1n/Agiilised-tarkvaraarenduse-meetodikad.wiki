# Extreme Programming (XP) Wiki (English Version)

## Theoretical Part

**Extreme Programming (XP)** is an Agile development methodology aimed at speed and simplicity, based on strict practices and guiding values. XP emphasizes short development cycles, continuous testing, and close collaboration. It focuses on user feedback and frequent releases to allow flexibility and real-time adaptation to customer needs.

### History
- **Creator**: Kent Beck, a leading software development expert.
- **Created**: In the 1990s, XP emerged to address the need for faster and higher-quality software development, inspired by projects emphasizing tight collaboration and quick changes.
- **Agile Method**: XP is one of the most popular Agile methodologies, focusing on small iterations, continuous code evolution, and tight teamwork.

### Implementation Challenges
- **High Discipline Requirement**: Demands strict adherence to practices like pair programming, continuous integration, and frequent releases.
- **Intensive Communication**: Requires close cooperation with the team and client, which can be hard in distributed teams.
- **Developer-Focused**: XP emphasizes technical excellence but may lack in project management structures, making **Scrum** or **Kanban** more suitable for some organizations.
- **Unsuitable for Large Projects**: Best for small teams (3–10 members); larger teams might struggle with XP's communication needs.
- **Hard to Combine with Hybrid Methods**: Unlike Scrum or Kanban, XP doesn't integrate easily with hybrid approaches.

### When to Use XP
- Small teams with strong technical requirements.
- Projects requiring high code quality.
- Frequently changing requirements.

## XP Core Values

1. **Simplicity** – Focus on the simplest effective solution.
2. **Communication** – Open communication among team members.
3. **Feedback** – Constant interaction with the client to adjust quickly.
4. **Courage** – Openness and responsibility in addressing problems.
5. **Respect** – Mutual respect builds trust and shared responsibility.

## XP Principles

1. **Rapid Feedback**
2. **Assumed Simplicity (YAGNI, DRY)**
3. **Incremental Change**
4. **Embrace Change**
5. **Quality Work**

## 5 Phases of XP and Iterative Cycle

1. **Planning**: User stories, estimation, release planning, and spikes.
2. **Designing**: Simple, logical design.
3. **Coding**: Pair programming, coding standards, continuous integration, collective code ownership.
4. **Testing**: Test-Driven Development (TDD), acceptance tests.
5. **Listening**: Constant communication with stakeholders.

## 12 XP Practices

1. Planning Game  
2. Customer Tests  
3. Small Releases  
4. Simple Design  
5. Pair Programming  
6. Test-Driven Development (TDD)  
7. Refactoring  
8. Collective Code Ownership  
9. Continuous Integration  
10. Sustainable Pace  
11. Metaphor  
12. Coding Standards

### Grouping XP Practices

1. **Collaboration Practices**: Pair Programming, Collective Ownership, Sustainable Pace, Communication  
2. **Code Quality Practices**: TDD, Refactoring, Coding Standards, Simple Design  
3. **Project Management Practices**: Planning Game, Small Releases, Customer Tests, Metaphor

## Refactoring in XP
XP teams use refactoring to deliver clean, valuable code in every iteration, improving structure and readability without changing functionality.

## ERD (Entity-Relationship Diagram) in XP
Visual representation of data helps ensure shared understanding from the early phases.

### Why ERD?
- Visualizes the structure for all stakeholders
- Helps simplify design
- Aids in refactoring and documentation

### ERD Elements
- **Entity** – Object like User, Order
- **Attribute** – e.g., name, price
- **Relationship** – e.g., User places Orders

### Example: E-Shop ERD
Entities: Customer, Order, Product, Payment, Category, Stock

## Practical Assignment: News Generator

**Goal**: Create a simple news generator app following XP values.

### User Stories:
- User selects category (Tech, Sports, Economy)
- System generates random news with date
- User can add news manually
- User can regenerate the list

### Technologies: Python (console app)

## Source:
https://www.altexsoft.com/blog/extreme-programming-values-principles-and-practices/
