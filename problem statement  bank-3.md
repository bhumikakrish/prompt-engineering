#### **Problem Statement: Customer Query Classification Using Prompt Engineering**



a customer support company should need to take thousands of review and queries then analyse it based on the what they should expect. and to prioritize the customer requires the company need on e AI system which analyse the queries then identifies the urgency level  of the each question.

the requirements to analyse the input should be in natural language  and every query is give output in single level representing the urgency level. but the thing is output should be in the three forms high, medium, low .



**Input**: A customer query in natural language.

**Output**: A single word representing the urgency level.



To better understanding ,have some examples like queries --> expected output



My bank account has been hacked, and money is being stolen. -->High

My internet has been down for the entire day, affecting my work.--> High

I haven't received my refund for the last seven days.--> Medium

Can you tell me how to update my profile picture?--> Low

I need to change my delivery address for an order arriving tomorrow.-->Medium

I would like to know about your available subscription plans.--> Low

I lost access to my account and cannot complete an urgent payment.-->High 



**Constraint**: The output must contain exactly one word: High, Medium, Low or unknow. No

explanations, punctuation, or additional text are allowed.



**unknow**: input is unrelated to customer support, meaningless, or outside the scope of urgency classification.



As mentioned in the above the AI system takes the input that's analyse the queries and then identifies its belong to which level of urgency and give output should as mentioned like high, low, medium. 

now take input just give output as low, medium, or high.



act like you are assistant





