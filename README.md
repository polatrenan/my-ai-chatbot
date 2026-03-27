[chatbot (1).py](https://github.com/user-attachments/files/26313349/chatbot.1.py)
import random
from datetime import datetime

# AI Chatbot database
responses = {
    "hello": ["Hoi! Hoe gaat het?", "Hallo daar! 👋", "Hey! Leuk je te spreken!"],
    "hoe gaat het": ["Prima met mij! Met jou?", "Goed, bedankt dat je vraagt!", "Ik ben in topvorm! 😊"],
    "wat is je naam": ["Ik ben ChatBot! Jouw AI assistent", "Ze noemen me ChatBot", "Ik ben ChatBot, aangenaam!"],
    "help": ["Ik kan je helpen met vragen! Probeer 'hallo', 'hoe gaat het', 'wat is je naam', 'dag'", "Typ vragen en ik antwoord! 💬"],
    "dag": ["Tot ziens! 👋", "Dag! Fijne dag!", "Tot snel!"],
    "bedankt": ["Graag gedaan! 😊", "Altijd plezier!", "Happy to help!"],
    "grappig": ["Haha! 😄", "Je bent grappig!", "Dat vond ik ook!"],
}

def get_response(user_input):
    """Geef een AI-respons op basis van wat de gebruiker zegt"""
    user_input = user_input.lower().strip()
    
    # Check voor exacte matches
    for key in responses:
        if key in user_input:
            return random.choice(responses[key])
    
    # Default respons
    default_responses = [
        "Interessant! Vertel me meer! 🤔",
        "Ik snap het! Wat nog meer?",
        "Cool! Heb je meer vragen?",
        "Dat is leuk! En verder? 😊"
    ]
    return random.choice(default_responses)

def main():
    """Hoofdfunctie voor de chatbot"""
    print("=" * 50)
    print("🤖 WELKOM BIJ DE AI CHATBOT! 🤖")
    print("=" * 50)
    print("Typ je vragen of zeg iets! (typ 'stop' om af te sluiten)")
    print(f"Gestart op: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print("-" * 50)
    
    while True:
        user_input = input("\nJij: ").strip()
        
        if not user_input:
            continue
        
        if user_input.lower() == 'stop':
            print("ChatBot: Tot ziens! 👋")
            break
        
        response = get_response(user_input)
        print(f"ChatBot: {response}")

if __name__ == "__main__":
    main()
