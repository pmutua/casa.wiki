Here's an example of what you might include in the endpoints.yml file for a real estate agent bot to integrate with Facebook, WhatsApp, and Slack based on the current use case:

```yml

action_endpoint:
  url: "http://localhost:5055/webhook"

tracker_store:
  type: "mongodb"
  url: "mongodb://host:port/database"
  db: "rasa"
  username: "user"
  password: "password"

event_broker:
  type: "pika"
  url: "amqp://guest:guest@rabbitmq:5672"
  queue: "rasa_events"

# Channels Configuration

channels:
  - name: "facebook"
    token: "your_facebook_verify_token"
    secret: "your_facebook_secret_key"
    page-access-token: "your_facebook_page_access_token"
    max_message_length: 640
  - name: "whatsapp"
    account_sid: "your_whatsapp_account_sid"
    auth_token: "your_whatsapp_auth_token"
    phone_number: "your_whatsapp_phone_number"
  - name: "slack"
    token: "your_slack_token"
    channel: "your_slack_channel"


```

The action_endpoint section is used to configure the URL of the endpoint where the bot's actions will be executed.
The tracker_store section is used to configure the database where the conversation data will be stored, in this case it's MongoDB
The event_broker section is used to configure the messaging queue that will be used to send events between the bot and the connector, in this case it's Pika.

The channels section is used to configure the channels that the bot will use to communicate with users. In this case, it's Facebook, WhatsApp, and Slack. Each channel has its own configuration, such as the token and secret for Facebook, account_sid, auth_token, phone_number for WhatsApp, and token and channel for Slack.
You will need to replace the credentials in this example with the actual credentials you obtained from the Facebook Developers website, Twilio website and Slack API website

Please note that this is just an example and it might not be suitable for all use cases, you should adjust the endpoints.yml file based on your specific use case and requirements.