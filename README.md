# japheth-kitil-mboya-AI-assinment

import openai
openai.api_key = "YOUR_API_KEY"

MODEL = "gpt-4o-mini"
def chat_with_ai(user_input):
    try:
        response = openai.ChatCompletion.create(
            model=MODEL,
            messages=[
                {"role": "system", "content": "You are a helpful, friendly student assistant who explains concepts clearly."},
                {"role": "user", "content": user_input}
            ],
            temperature=0.7
        )

        return response['choices'][0]['message']['content']

    except Exception as e:
        return f"Error: {e}"

def main():
    print("=" * 50)
    print(" SMART AI STUDENT ASSISTANT")
    print("=" * 50)
    print("Ask me anything about your studies!")
    print("Type 'exit' to quit.\n")

    while True:
        user_input = input("You: ")

        if user_input.lower() in ["exit", "quit"]:
            print("\n Goodbye! Happy studying!")
            break

        if user_input.strip() == "":
            print(" Please enter a question.\n")
            continue

        print("\n Thinking...\n")
        response = chat_with_ai(user_input)

        print("AI:", response)
        print("-" * 50)

if __name__ == "__main__":
    main()
