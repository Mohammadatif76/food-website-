# food-website-
12:02
class FoodStoleGame:
    def _init_(self):
        self.fridge = {
            "pizza": 3,
            "burgers": 2,
            "soda": 5,
            "ice_cream": 1,
            "cookies": 4
        }
        self.suspects = ["Alice", "Bob", "Charlie", "Dana", "Eve"]
        self.thief = random.choice(self.suspects)
    
    def display_fridge(self):
        print("\n🍕 Current Fridge Contents:")
        for food, amount in self.fridge.items():
            print(f"  {food.capitalize()}: {amount}")
    
    def accuse(self, name):
        if name.lower() == self.thief.lower():
            return True, f"🎉 Correct! {self.thief} stole the food! 🎉"
        else:
            return False, f"❌ Wrong! {name} is innocent. Try again!"
    
    def steal_food(self):
        food_list = list(self.fridge.keys())
        stolen_food = random.choice(food_list)
        if self.fridge[stolen_food] > 0:
            self.fridge[stolen_food] -= 1
            print(f"\n😈 {self.thief} stole a {stolen_food}!")
            time.sleep(1)
    
    def play(self):
        print("🔍 Welcome to FOOD STOLE Detective!")
        print("Someone is stealing from the fridge...")
        
        for round_num in range(3):
            self.steal_food()
            self.display_fridge()
            print(f"\nRound {round_num + 1}/3")
            print("Who do you think the thief is?")
            
            guess = input("Enter suspect name: ").strip()
            correct, message = self.accuse(guess)
            print(message)
            
            if correct:
                print("\n🏆 You caught the thief! Game Over.")
                return
            
            time.sleep(1)
        
        print(f"\n💔 Game Over! The thief was {self.thief}!")
        self.display_fridge()

# Run the game
if _name_ == "_main_":
    game = FoodStoleGame()
    game.play()
