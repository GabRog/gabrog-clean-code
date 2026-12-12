Source: https://www.thinkcode.se/blog/2016/06/22/cucumber-antipatterns

Cucumber is designed to be a collaboration tool, that creates a living documentation that is possible to automate, of the behavior I want n the system. 

# Bad collaboration
---
Cucumber should not document what was developed, but it should drive the development - writing feature files should be written before the code is created, so from the very beginning there is a common agreement what the software is supposed to do. 

The scenarios should not be written by business people in isolation, because they tend to be unstable. To be able to automate the scenarios, they often need to be changed - but because of rewriting the common understanding is usually lost. 

The scenarios should not be created without business people not to miss an opportunity to have realistic users, realistic data.

Scenario should not be on a too high level, because you can't really trust it. Example should be concrete, not leave a lot of freedom to the implementer, it should assume that the implementer understands the requirement perfectly and will not make any mistake.

```
# Too high level, describes business rule and does not contain any example
Given a bank account
When I withdraw some money
Then the balance should be the original balance minus the amount withdrawn
```

```
# Too much of freedom for implementer, incorrect assumption he understands perfectly the requirements

Given the system is turned on
When it is used
Then it should work perfectly
```

Trap that falls into PO or business analyst alone. 

# No living documentation
---
Test to conduct: Take a scenario, show to someone who is not familiar with the domain and ask if they can describe the functionality the scenario represents. If person can't describe what the system is supposed to do: the documentation is bad. 

Bad practices:
- too many steps,
- incidental details (that don't describe a business rule, but rather a journey through the application)
- how it should be used rather than the behavior that is supposed to be verified

TODO: continue here


# Feature coupled step definitions
---
Step definitions that cannot be reused across features or scenarios - leads to explosion of step definitions, code duplication, high maintenance costs. 

How to deal with it?
1. Organise steps by domain concept
2. Use domain-related names for my steps and step definition files. 

# Conjunction steps

Uninreflected linguistic form that joins together sentences, clauses, phrases or words.

Don't reuse steps that combine a bunch of different things. This makes steps too specialised and hard to reuse. 
Use instead `And` and `But` keywords in Cucumber.

```
Given I have shades and a brand new Mustang
```
should be transformed to
```
Given I have shades  
And I have a brand new Mustang
```

To combine several steps into one to make scenarios easier to read (several preconditions in given step) - do not call steps from step definitions. The best way is to extract individual helper methods and call this methods from step definition. 

**Step should be as atomic as possible.**


