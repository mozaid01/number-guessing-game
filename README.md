import random
import time

def slow(text):
    for ch in text:
        print(ch, end="", flush=True)
        time.sleep(0.02)
    print()

rewards = {
    "small": [
        "🍫 Chocolate Bar",
        "🎧 Cool Earphones",
        "🧢 Stylish Cap",
        "📘 Secret Notes"
    ],
    "medium": [
        "⌚ Smart Watch",
        "🎮 Gaming Mouse",
        "🎒 Trendy Backpack",
        "💡 LED Desk Lamp"
    ],
    "crazy": [
        "🛵 Brand New Bike 😱",
        "📱 iPhone Pro Max 📱",
        "💻 Gaming Laptop 🔥",
        "✈ World Tour Ticket 🌍"
    ]
}

# 🔁 GAME LOOP
while True:
    slow("\n🫡 HELLO PLAYER ⚔️")
    slow("🎮 WELCOME TO CRAZY NUMBER GAME 🎮\n")

    slow("Choose your difficulty level:")
    slow("1️⃣ Easy (1–10)   ❤️❤️❤️❤️❤️")
    slow("2️⃣ Medium (1–50) ❤️❤️❤️❤️")
    slow("3️⃣ Hard (1–100)  ❤️❤️❤️")

    choice = input("\nEnter level (1 / 2 / 3): ")

    if choice == "1":
        max_num = 10
        lives = 5
        difficulty = "EASY"
    elif choice == "2":
        max_num = 50
        lives = 4
        difficulty = "MEDIUM"
    elif choice == "3":
        max_num = 100
        lives = 3
        difficulty = "HARD"
    else:
        slow("❌ Invalid choice! Restarting game...")
        continue

    secret = random.randint(1, max_num)
    slow(f"\n🔥 {difficulty} MODE ACTIVATED 🔥")
    slow("🎯 Guess the number... LET'S GO!\n")

    while lives > 0:
        try:
            guess = int(input("🔢 Enter your guess: "))
        except ValueError:
            slow("⚠️ Enter numbers only!")
            continue

        if guess == secret:
            slow("\n🎉🎉 JACKPOT !!! YOU NAILED IT !!! 🎉🎉")

            if difficulty == "EASY":
                gift = random.choice(rewards["small"])
            elif difficulty == "MEDIUM":
                gift = random.choice(rewards["medium"])
            else:
                gift = random.choice(rewards["crazy"])

            slow(f"🎁 YOUR REWARD: {gift}")
            slow("😎 YOU ARE A LEGEND!")
            break

        elif guess < secret:
            slow("📉 Too LOW! Aim higher 🚀")
        else:
            slow("📈 Too HIGH! Come down 🔻")

        lives -= 1
        slow(f"❤️ Lives remaining: {lives}")
        slow("-" * 30)

    if lives == 0:
        slow("\n💀 GAME OVER 💀")
        slow(f"😈 The secret number was: {secret}")
        slow("\n🔥 Thanks for playing CRAZY NUMBER GAME 🔥")


    # 🔁 PLAY AGAIN OPTION
    again = input("\n🔁 Do you want to play again? (yes / no): ").lower()
    if again != "yes":
        slow("\n🔥 Thanks for playing CRAZY NUMBER GAME 🔥")
        slow("👋 See you next time, LEGEND!")
        break
# number-guessing-game
