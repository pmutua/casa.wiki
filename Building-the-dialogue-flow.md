# Example 

Building a dialogue flow based on the intents and entities you've defined is an important step in creating a functional chatbot. The dialogue flow determines how the chatbot will respond to different inputs from the user, and how it will guide the conversation towards achieving the user's goal.

Here's an example of how the dialogue flow might be structured for a real estate agent bot, based on the intents and entities provided:

## "greeting":

**User:** "Hi there!"
**Chatbot:** "Hello! How can I help you today?"


## "find_property":

**User:** "I'm looking for a 3-bedroom house in Los Angeles for under $500,000."

**Chatbot:** "I can certainly help you with that! Let me check my listings for 3-bedroom houses in Los Angeles under $500,000. Please provide me your email address, so I can send you the list of matching properties."
User: "my email is [xyz@gmail.com](mailto:xyz@gmail.com)"
Chatbot: "I've sent you the list of properties matching your criteria to [xyz@gmail.com](mailto:xyz@gmail.com). Is there anything else I can help you with?"

## "list_properties":

**User:** "I'd like to see a list of all properties for sale in your database"

**Chatbot:** "Sure thing! Let me check my listings for you. Please provide me your email address, so I can send you the list of all properties."

**User:** "my email is [xyz@gmail.com](mailto:xyz@gmail.com)"

**Chatbot:** "I've sent you the list of all properties to [xyz@gmail.com](mailto:xyz@gmail.com). Is there anything else I can help you with?"

## "schedule_visit":

**User:** "I'd like to schedule a visit to one of the properties on the list you sent me"

**Chatbot:** "Of course! Please let me know which property you're interested in visiting, and what date and time works best for you."

**User:** "I want to visit the property at 123 Main St, on next saturday at 10 am."

**Chatbot:** "I've scheduled a visit for you to see the property at 123 Main St, next Saturday at 10 am. Please check your email for confirmation and details."

## "get_agent_info":

User: "Can you tell me more about the agent handling this property?"

**Chatbot:** "Sure, the agent handling this property is John Smith. He has been in the real estate industry for over 5 years and has helped many customers find their dream home. Would you like me to connect you with him?"

**User:** "Yes, please"

**Chatbot:** "I have sent an email to John Smith with your contact details, He will reach out to you as soon as possible."

## "goodbye":

**User:** "Thanks for your help, I am done for now."

**Chatbot:** "You're welcome! Don't hesitate to reach out if you need any further assistance. Have a great day!"
This dialogue flow provides a general idea of how the chatbot could respond to different inputs from the user and guide the conversation towards achieving the user's goal. However, you would also want to consider adding more intents, entities, and dialogue flow to cover other scenarios and handle edge cases.
Also, it's important to keep testing the dialogue flow and making adjustments as necessary.


# Decision Tree

<iframe width="768" height="432" src="https://miro.com/app/live-embed/uXjVPBpjCAs=/?moveToViewport=-1185,-818,5823,3190&embedId=152234847428" frameborder="0" scrolling="no" allow="fullscreen; clipboard-read; clipboard-write" allowfullscreen></iframe>


<center>
 <iframe width="768" 
         height="432" 
         src="https://miro.com/app/live-embed/uXjVPBpjCAs=/?moveToViewport=-1185,-818,5823,3190&embedId=152234847428" 
         scrolling="no"
         allow="fullscreen;
         clipboard-read; clipboard-write"
         allowfullscreen>
 </iframe>
</center>
