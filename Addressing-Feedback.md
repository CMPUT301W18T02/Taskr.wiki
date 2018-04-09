## Reuse Statement
> Reuse statement: Unsatisfactory +0
Missing, No documentation found on the team wiki. <br>
>Improvement: Include a reuse statement in your wiki.

<b>Improvement:</b> [Reuse Statement]()

## OOD
> OOD: Satisfactory +1
Missing classes 
Inconsistent with code ( example: elastic search classes not shown in UML, TaskList adapter not shown in UML) <br>
> Improvement: 
Update UML diagram according to the code
Activities should be shown with a proper relationship to the object they are making changes to.
Boundary control entity marking should be shown.

<b>Improvement: </b>[UML Diagram](https://github.com/CMPUT301W18T02/Taskr/wiki/Object-Oriented-Design-UML-Diagram) updated. Activities now have relationships to objects they change, and boundary control entitiy marking is included in an additional diagram below the OOP UML diagram.

## Test Cases
>Test Cases: Satisfactory +1
Many test cases have no runnable methods defined inside,  
(SearchForTaskTest, ViewTaskTest, AddTaskTest)<br>
Improvement: 
Define runnable methods for defined test classes.
More intent and unit tests are needed to check against requirements.
( refer to your use cases, and define tests whenever possible ) 

<b>Improvement: </b> [Tests](https://github.com/CMPUT301W18T02/Taskr/tree/master/app/src/test/java/ca/ualberta/taskr/models) added for remaining use cases.

## Documentation 
>Code Documentation: Satisfactory +0.5
Many classes have no javadoc or comments<br>
Improvement:
Write Javadoc and comments for each class and methods.

<b>Improvement:</b> [Dokka documentation](https://cmput301w18t02.github.io/Taskr/) (Kotlin's Javadoc equivalent) added for every class.


