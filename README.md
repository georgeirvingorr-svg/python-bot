# python-bot
a self made AI which will just be called George.
from openai import OpenAI
client = OpenAI(api_key="your_api_key_here")

while True:
    user_input = input("You: ")
    if user_input.lower() == "exit":
        break

    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": user_input}]
    )

    print("AI:", response.choices[0].message.content)
