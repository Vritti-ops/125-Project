#   a125_game.py
#   This is game code
import turtle
import random
import time 


#----- Configuration & Setup
#----- Setup for window & global variables
screen = turtle.Screen()
screen.setup(width=600, height=600)
screen.bgcolor("black")
screen.title("PLTW Neon Ninja: 60s Sprint")
screen.tracer(0)


# Constants
TIME_LIMIT = 60
COMBO_THRESHOLD = 0.5


# Game State Variables
score = 0
lives = 3
game_active = True
gravity = -0.6
items = []
start_time = time.time()
last_slice_time = 0
combo_count = 0


#----- Turtle Initialization


def create_writer(color, pos):
    """Helper to create text-writing turtles"""
    t = turtle.Turtle(visible=False)
    t.penup()
    t.color(color)
    t.goto(pos)
    return t


ui = create_writer("white", (-270, 260))
timer_writer = create_writer("white", (160, 260))
combo_writer = create_writer("#f1c40f", (0, 50))


#----- Game Functions


def update_ui(message=None):
    """Updates the score and life display"""
    ui.clear()
    ui.goto(-270, 260)
    ui.write(f"Score: {score} | Lives: {lives}", font=("Verdana", 14, "bold"))
    if message:
        ui.goto(0, 0)
        ui.color("#ff4757")
        ui.write(message, align="center", font=("Verdana", 36, "bold"))
        ui.goto(0, -50)
        ui.write(f"Final Score: {score}", align="center", font=("Verdana", 18, "normal"))


def handle_timer():
    """Manages the 60-second countdown"""
    global game_active
    if game_active:
        elapsed = int(time.time() - start_time)
        remaining = TIME_LIMIT - elapsed
       
        if remaining <= 0:
            remaining = 0
            game_active = False
            update_ui("TIME'S UP!")
           
        timer_writer.clear()
        if remaining <= 10: timer_writer.color("red")
        timer_writer.write(f"Time: {remaining}s", font=("Verdana", 14, "bold"))


def spawn_item():
    """Creates a new game object (Fruit or Bomb)"""
    if not game_active: return
    t = turtle.Turtle()
    t.hideturtle()
    t.penup()
   
    # Determine type
    if random.random() < 0.20:
        t.shape("circle"); t.color("#2f3542"); t.type = "bomb"; t.shapesize(2.0)
    else:
        t.shape("circle")
        t.color(random.choice(["#ff007f", "#32ff7e", "#7efff5", "#ffaf40"]))
        t.type = "fruit"; t.shapesize(1.5)
       
    t.goto(random.randint(-220, 220), -300)
    t.vx = random.randint(-5, 5)
    t.vy = random.randint(18, 25)
    t.showturtle()
    items.append(t)


def on_click_action(x, y):
    """Event handler for mouse clicks (Slicing)"""
    global score, lives, game_active, last_slice_time, combo_count
    if not game_active: return


    now = time.time()
    for item in items:
        if item.isvisible() and item.distance(x, y) < 45:
            item.hideturtle()
            if item.type == "bomb":
                lives -= 1
                combo_count = 0
                if lives <= 0:
                    game_active = False
                    update_ui("OUT OF LIVES")
                update_ui()
            else:
                # Combo Logic
                if (now - last_slice_time) < COMBO_THRESHOLD:
                    combo_count += 1
                else:
                    combo_count = 1
                score += combo_count
                last_slice_time = now
                update_ui()


#----- Main Execution
def game_loop():
    """The recursive loop that drives the game"""
    if game_active:
        handle_timer()
       
        # Spawn logic
        if random.random() < 0.06:
            spawn_item()


        # Physics and cleanup
        for item in items[:]:
            item.vy += gravity
            item.setx(item.xcor() + item.vx)
            item.sety(item.ycor() + item.vy)


            if item.ycor() < -320:
                item.hideturtle()
                if item in items: items.remove(item)


        screen.update()
        screen.ontimer(game_loop, 30)
    else:
        # Final Screen Refresh
        for item in items: item.hideturtle()
        screen.update()


#----- Register the click event
screen.onclick(on_click_action)


#----- Start Game
update_ui()
game_loop()


#---- End Game
screen.mainloop()
