When you start a rule modeling project, all you may have is a set of rule statements in English provided by the business users.
Essentially that's the specification.
But you can capture that in a DMN like this:

![image](https://github.com/user-attachments/assets/8f9b4aed-d449-4343-aba6-f873d1aacfb0)

Then you can add more detail to the model like this:

![image](https://github.com/user-attachments/assets/8f6ba68a-f1b2-4cfc-a599-8e6fc96ce997)

Now you could start filling in the details in each box to implement those rules - should it be a decision table or an expression?

Or you could decide to create a very simple simulation model by adding some minimal expressions in the boxes like this:

![image](https://github.com/user-attachments/assets/448b12cd-3bb4-4bc7-973a-a551fe1f92e5)

The expressions just need to be enough to connect with the box above. For example:

![image](https://github.com/user-attachments/assets/fa3ec110-1897-40c2-a130-b3ee72eae3f9)

Once that is done you will have an executable model that you can use - obviously it won't handle every case - but it enables you to define and test the interface with the rule model. In fact the developers that will ultimately invoke your completed decision model can take the simulation model an use to to test the interfaces. This gives you a change to detect interface mismatches very early on in the development life cycle.

Now you can start filling in the details of each box.

You could start at the top with the higher level parts of the decision and work your way down or start at the bottom and work your way up..

Regardless of which strategy you use the methodology is the same:
* fill in the details of a box
* check for syntax errors
* check for validation errors (completeness, consistency, redundancy etc)
* test the box in isolation (you may need temporary input ovals for this when going top down.

## Top Down Strategy
For example if we just wanted to test the top level table without having to worry about the lower levels we could do it like this:

![image](https://github.com/user-attachments/assets/42b4fe5f-1208-4fc1-b554-2b4c8550149d)

Not that because we do not have the lower tables connected they cannot pass in the value of vipAccess - so we need a temporary input variable until we are ready to connect it.

Once we have tested this single table for all possible inputs (there are only four) we can remove the temporary input "vipAccess" and connect the lower table which will now use its rules to figure out vipAccess

Now we can add the vip access table into the mix

![image](https://github.com/user-attachments/assets/66ca5dc8-b347-4383-a661-2004f522d470)

This time we us the temporary input "season"
And finally 
## Bottom Up Strategy