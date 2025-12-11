# Xyber-protocol
import time
import random

# Quiz Game in Python

def create_quiz():
    # You can easily add more questions here!
    questions = [
        {
            "question": "What does blockchain provide for AI, according to Xyber?",
            "options": ["A) More intelligence", "B) Ownership, payments, autonomy, composability", "C) Faster training", "D) Central control"],
            "answer": "B"
        },
        {
            "question": "What is the main role of the $XYBER token?",
            "options": ["A) Only governance voting", "B) Payments, upgrades, and coordination", "C) Staking rewards only", "D) NFT minting"],
            "answer": "B"
        },
        {
            "question": "Who painted the Mona Lisa?",
            "options": ["A) Vincent van Gogh", "B) Pablo Picasso", "C) Leonardo da Vinci", "D) Michelangelo"],
            "answer": "C"
        },
        {
            "question": "What is 12 × 12?",
            "options": ["A) 124", "B) 144", "C) 132", "D) 156"],
            "answer": "B"
        },
        {
            "question": "In which year did World War II end?",
            "options": ["A) 1943", "B) 1944", "C) 1945", "D) 1946"],
            "answer": "C"
        }
    ]
    return questions

def run_quiz():
    questions = create_quiz()
    random.shuffle(questions)  # Randomize question order
    score = 0
    total_questions = len(questions)

    print("=== Welcome to the General Knowledge Quiz! ===\n")
    print("Answer with the letter (A, B, C, or D). Let's begin!\n")
    time.sleep(2)

    for i, q in enumerate(questions, 1):
        print(f""

        print(f"Question {i}/{total_questions}")
        print(q["question"])
        for option in q["options"]:
            print(option)

        # Optional: Add a 15-second timer per question
        start_time = time.time()
        answer = input("\nYour answer (A/B/C/D) or 'q' to quit: ").strip().upper()

        # Timer check (uncomment the lines below if you want time limit)
        # if time.time() - start_time > 15:
        #     print("⏰ Time's up!")
        #     answer = "TIMEOUT"

        if answer == 'Q':
            print("Quiz terminated by user.")
            break
        elif answer == q["answer"]:
            print("✓ Correct!\n")
            score += 1
        else:
            print(f"✗ Wrong! The correct answer was {q['answer']}\n")

        time.sleep(1)

    # Final results
    print("=== Quiz Finished! ===")
    print(f"You scored {score}/{total_questions} ({score/total_questions*100:.1f}%)")

    if score == total_questions:
        print("🎉 Perfect score! You're a genius!")
    elif score > total_questions * 0.8:
        print("🏆 Excellent job!")
    elif score > total_questions * 0.5:
        print("👍 Good effort!")
    else:
        print("📚 Keep learning – you'll do better next time!")

if __name__ == "__main__":
    while True:
        run_quiz()
        play_again = input("\nDo you want to play again? (y/n): ").strip().lower()
        if play_again != 'y':
            print("Thanks for playing! Goodbye! 👋")
            break
        print("\n" + "="*50 + "\n")
