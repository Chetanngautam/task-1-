# task-1-
chat bot 
def simple_chatbot():
    print("Chatbot: Hello! I am a simple chatbot. Type 'bye' to exit.")

    while True:
        user_input = input("You: ").lower()

        # Exit condition
        if "bye" in user_input:
            print("Chatbot: Goodbye! Have a great day.")
            break

        # Greetings
        elif any(word in user_input for word in ["hi", "hello", "hey"]):
            print("Chatbot: Hello! How can I help you today?")

        # Asking about chatbot
        elif "who are you" in user_input or "what are you" in user_input:
            print("Chatbot: I’m a simple chatbot created with Python!")

        # Asking about weather
        elif "weather" in user_input:
            print("Chatbot: I can’t check the weather right now, but I hope it's nice where you are!")

        # Asking about name
        elif "your name" in user_input:
            print("Chatbot: I don’t have a name yet. What would you like to call me?")

        # Fallback response
        else:
            print("Chatbot: Sorry, I don’t understand that. Can you rephrase?")

# Run the chatbot
simple_chatbot()
