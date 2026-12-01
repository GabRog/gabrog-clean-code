Page Object Model (POM) is a design pattern that represents each significant screen or component of a user interface as a class.

**Goal**: Human should be able to read tests like workflows.

|     | Rule                                              | Description    |
| --- | ------------------------------------------------- | -------------- |
| 1   | One class per page/component                      | Class boundary |
| 2   | Locators as getter methods                        |                |
| 3   | Actions as methods with intention-revealing names |                |
| 4   | No assertions in the POM                          |                |
| 5   | A base page and waits                             |                |

### One Class Per Page/Component

#### Rules

1. Class boundary should match a stable product boundary.
2. Prefer page objects for navigable views: new URL route or primary screen title usually deserved its own page.
3. If the page class exceeds few hundred lines of interaction logic, extract component or responsibility to separate class and compose it into the page, add getter method for extracted part. 
4. If an object is a small component used in many places, model it as component object
5. Prefer shared component objects for repeated widgets such as: header, footer, date picker, data table, modal.
6. Name classes after user language used in the product.
7. A wizard with multiple steps can be one page with step methods, or step objects if each step is large.
8. Admin and student views of "the same" concept are often different pages if layouts and actions differ

#### Boundary heuristics

- New



