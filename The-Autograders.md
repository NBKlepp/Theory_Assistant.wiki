The autograder is the raison d'etre of the TheoryAssistant package. Two sample autograder programs are provided in this repo, and they are described in this page. 

# The First Autograder

The first autograder can be found in the `SampleGrader/` directory at `SampleGrader/src/main/scala/grader/SampleGrader1.scala`. It is intended to be used with the first sample solution set at `data/solutions1/`. The idea behind this autograder is that the "hard work" is completed by the instructor on the front end, while the auto-grader is written just to parse the solutions and submissions and compare the two for equality. This may not necessarily be the smartest use of the TheoryAssistant package, but it is a viable use of the package. 

First a Map object is created to store the evaluation scores corresponding to each exercise on the assignment. Next, a Parser object is created which is capable of parsing the files describing the solution and submission machines for the assignment. The file containing the names of the exercises is provided to the application as a command line argument and accessible via the `args` array. 

The meat of the autograder is contained in the for loop at line 30 of the autograder. The for loop runs as a comprehension over the iterator returned by the Source.fromFile() static method defined in scala's `io.Source` package. Since the method is provided the path to the assignment file, each call to the iterator returns the name of one of the exercises in the assignment, which can then be passed to the Parser object to parse the corresponding file in the submissions and solutions directory. Parsing those files returns a submission machine and a solution machine. The equals method of the TheoryAssistant.DFA package will indicate whether the two machines recognize the same language. If the two machines recognize the same language, then then the scores data structure is updated to reflect the score for the submission. 

If, on the other hand, the two machines do not recognize the same language, then one of three possibilities is true: 

1. the submission machine accepts some strings which it should not accept, 
2. the submission does not accept all of the strings that it should accept, or
3. both of the above are true.

The DFA class in the TheoryAssistant package can be used to see which of the above apply. In the first case, we must check whether there are any strings which are recognized by the submission machine but not by the solution machine. In this case, the intersection of the language of the submission machine and the complement of the language of the solution machine will be some non-empty language - a question which we can easily answer using the public API of the TheoryAssistant package. In the second case, we must check whether there are any strings recognized by the solution machine but not by the submission machine. Here, the intersection of the language of the solution machine and the complement of the language of the submission machine will be non-empty; again, we can test this easily using the public API. Both cases are tested, the score for the exercise is updated, and feedback is printed out for the student. It is often more appropriate to print the feedback to a file which can be returned to the student than printing the feedback to the standard out, which is done here simply for demonstration purposes. 

## The Try/Catch Block