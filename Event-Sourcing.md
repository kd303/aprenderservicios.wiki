What is Event Sourcing? A simple definition:

Event sourcing is a way of persisting the state of an application by storing the history that shaped the application's current state. Instead of storing only current state in some fixed structural model, event sourced model stores the events that happened in the system in its entire lifetime.

Events:
Events are something that has already happened in past. Like fund transfer initiated, user logged in, user session data saved. Since they are past, they should be immutable.
it's a fact about application transition state. 

It should reflect business name or meaning, should not be named as "updated", "deleted" - Do not map to CRUD operations. should be a verb in past tense. For example "address corrected" and "address changed" may result in same data but have different business values.

Events being immutable cannot be changed or edited. For compliance, security or legal reasons you might want to change or deleted. Instead of delete - consider masking, anonymising the data.

Commandhandler receives the aggregates - will emit events.. 