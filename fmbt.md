# fMBT for Teamboard
[fMBT](https://01.org/fmbt) is a free model based testing tool.

Model based tests with fMBT require a user created model file that describes the states, inputs and transitions between states for the selected system. In the case of Teamboard different states can be understood as different pages (login, register, workspace ...) or dialogs. Inputs are elements like links, buttons, etc. that trigger transitions between states. Sometimes inputs don't trigger transitions but just modify variables of the test model.
In order to have a working test model the user needs to define the model of the system with all states and inputs of the system. These model files are the .aal files in fMBT.

fMBT can run tests with a test model differently  depending on the .conf file. For example you can define the heuristic that will be used:
`heuristic = lookahead(4)`.
The lookahead heuristic can be used with
`coverage  = perm(1)`
to find the fastest way to cover all the possible inputs and states of the model.

`heuristic = "weight(actions.w)"`
can be used to randomly go through inputs and the user can define weights for different inputs in the file actions.w. This way different test cases can be created just by setting some of the weights to 0 so they will not be executed and setting some of the input weights higher than others.

More documentation on the configuration file can be found [here](https://github.com/01org/fMBT/blob/master/doc/configuration.txt).
