//Most common uses tutorial

# Defining a Model

Suppose an unfair casino that uses a fair die and a biased one. We can model the casino in two ways.

## Complete definition

    (make-hmm-simple
       2 6 '(1 2 3 4 5 6) ;no of states, no of symbols, alphabet
       '(((:fair #\F) ;definition of the states and their associated labels
          (:biased #\B))
         (0.5 0.5) ;initial probabilities
         ((0.65 0.35) (0.45 0.55)) ;transition probabilities
         ((0.2 0.05 0.05 0.25 0.35 0.1) (0.4 0.2 0.05 0.05 0.15 0.15))) ;emission probabilities
       :alphabet-type 'fixnum ;optional, type of the alphabet
       :model-spec :complete)) ;type of definition


As we see, we define all probabilities in list forms. The syntax for the definition of each state is ([name|(group-name index)] [label]). For example (:fair #\F) is the fair state. If for instance two or more stated had the same optional group-name (requiring then a distinguished index), they would share the emission probabilities, which is more useful in the relevant definition.


## Relevant definition


    (make-hmm-simple
       2 6 '(1 2 3 4 5 6)  
       '((:fair #\F 
          .95 (:@ .95 :> .05) (1/6 1/6 1/6 1/6 1/6 1/6)) 
         (:biased #\B
          .05 (:fair .15 :@ .85) (5/10 1/10 1/10 1/10 1/10 1/10))
        :name :unfair-dice :alphabet-type 'fixnum :model-spec :relevant)


We only have to specify the actual connexions. Notice the use of the shortcuts, :@ to indicate a loop to itself, and :> to indicate a transition to the next defined state.


## Random Model

We can use the method (make-random-hmm-simple no-states no-emisions) to generate random models. Check the key parameters to adjust the creation.



# Generate Random Observation

Given a model HMM we can generate random observations running it with (hmm-run HMM observation-length). Three values are returned, the observation, the labels of the followed path, and the actual followed path of states.


# Forward, Backward, and Viterbi

For the scaled and log-version algorithms:


    (forward-scl HMM coded-observation) -> log_probability & alpha matrix & scale
    (backward-scl HMM coded-observation scale) -> beta matrix ;scale is the output scale of forward-scl
    (viterbi-log HMM coded-observation) -> log_probability & path


The observation must be firstly coded with (cbook)


# Training a Model, Baum-Welch


    (baum-welch-scl HMM coded-observations)


The observations must be firstly coded with (cbook) or (cbook-list)