
***

<blockquote>
Defining intents and entities is a crucial step in building a chatbot using Rasa, as it allows the chatbot to understand what the user is saying and respond accordingly.
</blockquote>

***


When building a real estate agent bot as an example, you would likely want to include intents such as:

- "**greeting**" for when the user greets the chatbot
- "**find_property**" for when the user is looking for a specific property
- "**list_properties**" for when the user wants to see a list of properties for sale
- "**schedule_visit**" for when the user wants to schedule a visit to a property
- "**get_agent_info**" for when the user wants to know more about the agent
- "**goodbye**" for when the user wants to end the conversation

In addition to intents, you would also want to define entities, which are specific pieces of information that the chatbot needs to understand in order to complete a task. For the real estate agent bot, some examples of entities might include:

- "**property_type**" (e.g. "house", "apartment", "condo")
- "**location**" (e.g. "Nairobi","Eldoret","Isiolo","Meru", "Mombasa", "Nakuru", "Kitui")
- "**price_range**" (e.g. "under ksh500,000", "between ksh500,000 and ksh1,000,000")
- "**bedrooms**" (e.g. "2", "3")
- "**bathrooms**" (e.g. "1", "2")
- "**agent_name**" (e.g. "John Smith")

Once you've defined your intents and entities, you can use the Rasa NLU file to train the chatbot to understand and recognize them. This training process can involve providing the chatbot with examples of the intents and entities in the form of text inputs, and then adjusting the model's parameters until it can accurately recognize and extract intents and entities from new inputs.

It's also important to note that the intents and entities can change over time, as the business needs change and new opportunities arise. You should keep monitoring the performance and updating the intents and entities as necessary.