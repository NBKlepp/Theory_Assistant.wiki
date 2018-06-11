The core of the TheoryAssistant package is the representation of the Deterministic Finite Automaton (DFA) and Non-deterministic Finite Automaton (NFA) found in the classes of the same name. The public API for those classes includes constructors and various other methods useful in the design, analysis and evaluation of formal languages. 

# The Public API

There are several instance methods in the public API for the NFA and DFA classes which a user may find useful. The following is a description of some of those useful methods. 

1. Compute : The compute method takes a string as a parameter and returns a boolean value: `true` if the calling machine accepts the string and `false` otherwise. 

2. ComputeRecord : The compute record method returns the same information as the compute method, as well as the computational history of computing the string on the machine.  

3. Equals : The equals method takes another finite automaton as a parameter and returns a boolean value: `true` if the calling machine recognizes the same language as the parameter machine, and `false` otherwise. 

4. Complement : The complement method is callable on a finite automaton and returns a new finite automaton which recognizes the complement of the language of the calling machine over its alphabet. For instance, if the calling machine is a DFA which recognizes all strings over {0,1} with an even number of characters, then the return value would be a DFA which recognizes all strings over {0,1} with an odd number of characters. The type of the finite automaton returned by a call to complement is the same as the calling object.

5. Union : The union method takes as a parameter another finite automaton and returns an automaton which recognizes the union of the language of the calling machine and the language of the parameter machine. 

6. Intersect : The intersect method takes as a parameter another finite automaton and returns an automaton which recognizes the intersection of the language the calling machine and the language of the parameter machine. 

7. Concat : The concat method takes as a parameter another finite automaton and returns an automaton which recognizes the concatenation of the language of the calling machine and the language of the parameter machine. 

8. RecognizesEmptyLanguage : This method is callable on a finite automaton and returns a boolean value: true if the language of the machine is the empty set and false otherwise. 

# Instantiating Automata with Grafstate Syntax

You may be turned off by the cumbersome header for the constructor method for the finite automata classes. In deed, the class constructors are tedious and require the creation and specification of a number of lengthy data structures which is inconvenient at best. For this reason, TheoryAssistant uses a simpler syntax to describe and instantiate machine, one which is modeled on the [GrafState](http://cyn.io/grafstate/) syntax. GrafState is a tool developed by Prof. Bill Hollingsworth at the University of Georgia as an aid to undergraduate students in the exploration of formal languages and automata.  

A DFA is a five tuple, M=(Q,S,D,q0,F), where Q is the set of states, S is an alphabet (a set of symbols), D is a transition function with domain Q cross S and range Q, q0 is the start state of the machine, and F is the set of accept states. The following is a sample description of a machine in grafstate syntax as well as a description of each of the relevant parts of the description following.

## First Sample Machine Description

The following is a description of a DFA which recognizes all strings over the alphabet {0,1} which have an even length: 

```title="Sample_Machine1";
Q = {q0,q1};
S = {0,1};
d(q0,0)=q1;
d(q0,1)=q1;
d(q1,0)=q0;
d(q1,1)=q0;
q0=q0;
F={q0};
```
Now let's look closer at the individual pieces of the above description. 

### Line separators
White space in the description of a formal automata is ignored. Statements (lines) are separated by semicolons.

### The Title
Each machine description may contain an optional title specification. The syntax for the title description is `title = "some title";. The only valid characters in a title are alphanumeric characters (a-z, A-Z, 0-9), underscores, and white space. White space IS NOT ignored in describing a title. Please note that the title is the ONLY portion of the DFA description which is optional.

### The Set of States
The set of states is a required part of the description of a DFA. The syntax for the description of the set of states is `Q={q1,q2,q3};`. This would describe a set of states for a machine with three states. The description begins with `Q=` and the set of states is described by a comma separated list enclosed in squiggly brackets. See the note below in regards to the "NullState" question.

### The Alphabet 
The alphabet of the machine is a required part of the description of a DFA. The syntax for the description of the alphabet is `S={0,1};`. This would describe a set of symbols for a machine with an alphabet with just two symbols. The description begins with `S=` and the set of symbols is descrbied by a comma separated list enclosed in squiggly brackets. 

### The Transition Function
The transition function is a required part of the description of a DFA. It is described over a number of zero or more lines. Each pre-image of the transition function is mapped to an image by the following syntax: `d(q,a)=q';`, where `(q,a)` is the pre-image, and `q'` is the image. It is important to note that the transition function of a DFA is a well defined function. In other words, each pre-image in the domain must be related to an image in the range of the function. Often a DFA is more clearly and simply defined with a simplified transition function which only includes the "meaningful" transitions and states. In these cases there is an implicitly defined NullState is added to the set of states for the machine and the following rule is employed; for every pre-image in the domain of the transition function - for example (q,a) - for which a relation to the range is not defined, the following relation is added to the transition function: d(q,a)=NullState. 

### The Start State
The start state is a required part of the description of a DFA. The syntax for the description of the start state of a DFA is `q0=q;` where the state `q` is a member of the set of states `Q`. There can only be one start state, and it must also be a member of the set of states.

### The Accept States
The set of accept states is a required part of the description of a DFA. The syntax for the description of the set of accept states is `F={q1,q2,q3};`. The set of accept states, `F`, must be a subset of the set of states, `Q`. The description begins with `F=` and the set of states is described by a comma separated list enclosed in squiggly brackets. See the note below in regards to the "NullState" question.

## Second Sample Machine Description
Some times all of the states and transitions in a DFA are not necessary to understanding the function of the machine, and it is often the case that a machine is actually more clear when it employs a "null state" or "dead state" which the machine cannot leave once it enters the state. In this case the transition function from the null state on any symbol in the alphabet is back to the null state. The theory assistant syntax allows machines to be designed with an implicit null state according to the following rule: for any state, q, and any symbol, a, if an image for the pre-image (q,a) is not explicitly defined in the description of the machine then it is assumed that the following transition is intended: `d(q,a)=NullState`. In this case, the NullState need not be included in the set of states either; the existence of the NullState and any pre-image to image relations concerning it are all inferred implicitly. The following is a valid description of a machine which recognizes all strings over the alphabet {0,1} which do not contain any 1's:

```
title="Sample_Machine2a";
Q = {q0};
S = {0,1};
d(q0,0)=q1;
q0=q0;
F={q0};
```

In this case the existence of the Null State is inferred and the following is an equivalent, more explicit description of the same machine: 

```
title="Sample_Machine2b";
Q = {q0,NullState};
S = {0,1};
d(q0,0)=q1;
d(q0,1)=NullState;
d(NullState,0)=NullState
d(NullState,1)=NullState
q0=q0;
F={q0};
```