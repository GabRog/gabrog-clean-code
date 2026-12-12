Claude much better than Copilot: https://www.humanizingwork.com/ai-for-better-bdd/
Gherkin instructions for LLM: https://github.com/HumanizingWork/better-gherkin-with-ai

# Gherkin

Gherkin is a set of special keywords to give a structure and meaning to executable specifications.
Most lines in Gherkin document start with one of the keywords. Comments are permitted at the start of line, they begin with `#`.
Recommended indentation level is two spaces. 

Example
```feature
Feature: Guess the word

  # The first example has two steps
  Scenario: Maker starts a game
    When the Maker starts a game
    Then the Maker waits for a Breaker to join

  # The second example has three steps
  Scenario: Breaker joins a game
    Given the Maker has started a game with the word "silky"
    When the Breaker joins the Maker's game
    Then the Breaker must guess a word with 5 characters
```

Trailing portion (after the keyword) of each step is matched to a code block, called a step definition. 

## Keywords
---
Line that is not blank should start with Gherkin keyword followed by any text. 
Exceptions are free form descriptions underneath: `Example/Scenario`, `Background`, `Scenario Outline` and `Rule` lines. 

### Primary words

| Keyword                                         | Description |
| ----------------------------------------------- | ----------- |
| `Feature`                                       |             |
| `Rule`                                          |             |
| `Example`                                       |             |
| `Given`, `When`, `Then`, `But`, `And` for steps |             |
| `Background`                                    |             |
| `Scenario Outline` (or `Scenario Template`)     |             |
| `Examples` (or `Scenarios`)                     |             |
| `"""`                                           |             |
| `\|`                                            |             |
| `@`                                             |             |
| `#`                                             |             |
### Feature
---
High-level description of software feature and group related scenarios. First word in a document, followed by `:` and short text that describes the feature. Available for reporting, ignored at runtime.

Example:
```feature
@high and (@smoke or @gui)
Feature: Guess the word

  The word guess game is a turn-based game for two players.
  The Maker makes a word for the Breaker to guess. The game
  is over when the Breaker guesses the Maker's word.

  Example: Maker starts a game
```

Purpose is to provide important aspects of the feature:
- brief explanation,
- list of business rules (acceptance criteria)

Tags can be placed above `Feature` to group related features. 
In one file (`.feature`) there is only one `Feature`.

### Descriptions
---
Free-for descriptions that can be also place underneath `Example`/`Scenario`, `Background`, `Scenario Outline` and `Rule`. Anything is allowed to write as long as no line starts with a keyword. 
Descriptions can be in the form of Markdown. 

### Rule
---
Purpose of `Rule` is to represent one *business rule* that should be implemented. 
It provides additional information for a feature. `Rule` is used to group together several scenarios, that belong to this business rule. A `Rule` should contain one or more scenarios that illustrate the particular rule. 

Example
```feature
# -- FILE: features/gherkin.rule_example.feature
Feature: Highlander

  Rule: There can be only One

    Example: Only One -- More than one alive
      Given there are 3 ninjas
      And there are more than one ninja alive
      When 2 ninjas meet, they will fight
      Then one ninja dies (but not me)
      And there is one ninja less alive

    Example: Only One -- One alive
      Given there is only 1 ninja alive
      Then they will live forever ;-)

  Rule: There can be Two (in some cases)

    Example: Two -- Dead and Reborn as Phoenix
      ...
```

### Example
---
This is a concrete example that illustrates a business rule. It consists of a list of steps. 
Keyword `Scenario` is a synonym of `Example`. 
Recommendation: 3-5 steps per example. 
An example is also a test - this is an *executable specification* of the system. 

Pattern

| Keyword | Purpose          |
| ------- | ---------------- |
| Given   | Initial context  |
| When    | Event            |
| Then    | Expected outcome |

### Steps
---
Each step starts with `Given`, `When`, `Then`, `And`, or `But`.
Cucumber executes steps one by one in provided sequence. 
Keywords are not taken into account when looking for a step definition - I cannot have any of these keywords with the same text as another step (forces to come up with less ambiguous, more clean domain language). 

#### Given
Purpose: Initial context of the system - *scene* of the scenario. Put the system in a known state before user starts interacting with it. 
Action: Configuration of the system to well-defined state.
It can have several states. 

#### When
Purpose: Describe an event or an action - person interaction with system or triggered event by another system. 

#### Then
Purpose: Used to describe an expected outcome or result. 
Step should use an assertion to compare the actual outcome to the expected outcome. 
It should not look into the database - only outcome observable by the user should be verified. 

#### And, But
They can make an example easier to read

| Without                                                                                                                                                                                                | With                                                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Example: Multiple Givens<br>  Given one thing<br>  Given another thing<br>  Given yet another thing<br>  When I open my eyes<br>  Then I should see something<br>  Then I shouldn't see something else | Example: Multiple Givens<br>  Given one thing<br>  And another thing<br>  And yet another thing<br>  When I open my eyes<br>  Then I should see something<br>  But I shouldn't see something else |

#### *
Asterisk can be in place of any normal step keywords - this can be helpful when some steps are effectively list of things - better to express them in bullet points, where natural language might not read so elegantly. 

| Without                                                                                                                                                                    | With                                                                                                                                                                   |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Scenario: All done<br>  Given I am out shopping<br>  And I have eggs<br>  And I have milk<br>  And I have butter<br>  When I check my list<br>  Then I don't need anything | Scenario: All done<br>  Given I am out shopping<br>  * I have eggs<br>  \* I have milk<br>  \* I have butter<br>  When I check my list<br>  Then I don't need anything |

### Background

// TODO - continue here