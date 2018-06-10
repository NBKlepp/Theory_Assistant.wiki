# Automatic Grading with Theory Assistant 
 
Theory Assistant was written as a tool to aid instructors and instructors' assistants in administering courses in the subject of Formal Languages and Finite Automata, specifically to provide an API and framework to assist in the automated evaluation of exercises in the subject. This document is designed as an outline on how to use the TheoryAssistant package to design an "autograder" for evaluating submissions for exercises on designing finite automata for regular languages. The autograder is implemented in the SampleGrader directory of this repository. Please refer to the code in that directory for clarification. 

# The Assignment 

This autograder is written to evaluate an assignment which would typically be assigned to students in an introductory course on formal languages and automata. The exercises in this assignment come from the text \_Introduction to the Theory of Computation; 3ed_; they are exercises 1.4.a 1.4.c, 1.5.c, and 1.5.d. Here is the assignment:

## Provide DFAs which recognize the following languages, all of which are over the alphabet {a,b}:
### 1.4.a 
the set of all strings that have at least three a's and at least two b's. 
### 1.4.c 
the set of all strings that have at an even number of a's and one or two b's. 
### 1.5.c 
the set of all strings that contain neither the substring ab nor the substring ba
### 1.5.d 
all strings which are not in the language a*b*

# GrafState Syntax

A submission from a student solving the above exercises will consist of an  archive of files describing DFAs which recognize the above languages in a syntax modeled on the [GrafState](http://cyn.io/grafstate/) syntax. GrafState is a tool developed by Prof. Bill Hollingsworth at the University of Georgia as a tool to aid undergraduate students in the exploration of formal languages and automata.  A DFA is a five tuple, M=(Q,S,D,q0,F), where Q is the set of states, S is an alphabet (a set of symbols), D is a transition function with domain Q cross S and range Q, q0 is the start state of the machine, and F is the set of accept states. The syntax for describing such a machine follows:

## Line separators
White space in the description of a formal automata is ignored. Statements (lines) are separated by semicolons.
## The Title
Each machine description may contain an optional title specification. The syntax for the title description is `title = "some title";. The only valid characters in a title are alphanumeric characters (a-z, A-Z, 0-9), underscores, and white space. White space IS NOT ignored in describing a title. Please note that the title is the ONLY portion of the DFA description which is optional.

## The Set of States
The set of states is a required part of the description of a DFA. An example of the syntax for the description of the set of states is `Q={q1,q2,q3};`. This would describe a set of states for a machine with three states. The description begins with `Q=` and the set of states is described by a comma separated list enclosed in squiggly brackets. 

## The Alphabet 
The alphabet of the machine is a required part of the description of a DFA. An example of the syntax for describing the alphabet is `S={0,1};`. This would describe a set of symbols for a machine with an alphabet with just two symbols. The description begins with `S=` and the set of symbols is descrbied by a comma separated list enclosed in squiggly brackets. 

## The Transition Function
The transition function is described over a number of zero or more lines. Each pre-image of the transition function is mapped to an image by the following syntax: `d(q,a)=q';`, where `(q,a)` is the pre-image, and `q'` is the image. `` ∂