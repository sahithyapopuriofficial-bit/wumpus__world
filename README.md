<h1>ExpNo 9: Solve Wumpus World Problem using Python demonstrating Inferences from Propositional Logic</h1> 
<h3>Name: POPURI SAHITHYA                      </h3>
<h3>Register Number/Staff Id: 212225240106               </h3>
<H3>Aim:</H3>
<p>
    To solve  Wumpus World Problem using Python demonstrating Inferences from Propositional Logic
</p>
<h1>Problem Description</h1>
<hr>
<h2>Wumpus World</h2>
<hr>
The Wumpus world is a simple world example to illustrate the worth of a knowledge-based agent and to represent knowledge representation.

The figure below shows a Wumpus world containing one pit and one Wumpus. There is an agent in room [1,1]. The goal of the agent is to exit the Wumpus world alive. The agent can exit the Wumpus world by reaching room [4,4]. The wumpus world contains exactly one Wumpus and one pit. There will be a breeze in the rooms adjacent to the pit, and there will be a stench in the rooms adjacent to Wumpus.

![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/cd6b68dc-c79f-4dcb-8126-04da90d65912)

<center>Wumpus World Representation</center>
<p>
This is a python program that uses propositional logic sentences to check which rooms are safe. 

It is assumed that there will always be a safe path that the agent can take to exit the Wumpus world. The logical agent can take four actions: Up, Down, Left and Right. These actions help the agent move from one room to an adjacent room. The agent can perceive two things: Breeze and Stench.
</p>

<hr>

## PROGRAM/CODE:
```
# WUMPUS WORLD USING PROPOSITIONAL LOGIC

SIZE = 4

# Positions are represented as (x, y)
START = (1, 1)
WUMPUS = (2, 3)
PIT = (3, 2)
EXIT = (4, 4)

# Agent's current position
agent = START

# Knowledge base
no_pit = set()
no_wumpus = set()

pit_clauses = []
wumpus_clauses = []

known_pits = set()
known_wumpus = set()


# Find adjacent cells
def adjacent(x, y):
    cells = [
        (x, y + 1),  # Up
        (x, y - 1),  # Down
        (x - 1, y),  # Left
        (x + 1, y)   # Right
    ]

    return {
        (a, b) for a, b in cells
        if 1 <= a <= SIZE and 1 <= b <= SIZE
    }


# Propositional logic inference
def infer_hazards(clauses, excluded, known):
    changed = True

    while changed:
        changed = False

        for clause in clauses:
            remaining = clause - excluded - known

            if len(remaining) == 1:
                hazard = next(iter(remaining))

                if hazard not in known:
                    known.add(hazard)
                    changed = True

    return known


# Get percepts from the environment
def get_percepts(position):
    x, y = position

    breeze = any(
        cell == PIT for cell in adjacent(x, y)
    )

    stench = any(
        cell == WUMPUS for cell in adjacent(x, y)
    )

    return breeze, stench


# Update knowledge base
def update_knowledge(position):
    breeze, stench = get_percepts(position)
    neighbours = adjacent(*position)

    if breeze:
        pit_clauses.append(neighbours)
        print("Percept: BREEZE")
        print("Inference: A pit may exist in an adjacent cell.")
    else:
        no_pit.update(neighbours)
        print("Percept: NO BREEZE")
        print("Inference: Adjacent cells have no pits.")

    if stench:
        wumpus_clauses.append(neighbours)
        print("Percept: STENCH")
        print("Inference: Wumpus may exist in an adjacent cell.")
    else:
        no_wumpus.update(neighbours)
        print("Inference: Adjacent cells have no Wumpus.")

    infer_hazards(pit_clauses, no_pit, known_pits)
    infer_hazards(wumpus_clauses, no_wumpus, known_wumpus)

    print("\n--- KNOWLEDGE BASE ---")
    print("Known safe from pits:", sorted(no_pit))
    print("Known safe from Wumpus:", sorted(no_wumpus))
    print("Inferred pit locations:", sorted(known_pits))
    print("Inferred Wumpus locations:", sorted(known_wumpus))


# Display the world
def display_world():
    print("\nWUMPUS WORLD")

    for y in range(SIZE, 0, -1):
        row = ""

        for x in range(1, SIZE + 1):
            pos = (x, y)

            if pos == agent:
                symbol = " A "
            elif pos == WUMPUS:
                symbol = " W "
            elif pos == PIT:
                symbol = " P "
            elif pos == EXIT:
                symbol = " E "
            else:
                symbol = " . "

            row += "|" + symbol

        print(row + "|")
    print()


# Main program
print("===== WUMPUS WORLD =====")
print("A = Agent, W = Wumpus, P = Pit, E = Exit")

display_world()

print("Starting position:", agent)

update_knowledge(agent)

while True:

    print("\nPress u to move up")
    print("Press d to move down")
    print("Press l to move left")
    print("Press r to move right")
    print("Press q to quit")

    move = input("Enter your move: ").lower().strip()

    x, y = agent

    if move == 'u':
        new_position = (x, y + 1)

    elif move == 'd':
        new_position = (x, y - 1)

    elif move == 'l':
        new_position = (x - 1, y)

    elif move == 'r':
        new_position = (x + 1, y)

    elif move == 'q':
        print("Game terminated.")
        break

    else:
        print("Invalid input! Try again.")
        continue

    # Check grid boundaries
    if not (1 <= new_position[0] <= SIZE and
            1 <= new_position[1] <= SIZE):
        print("Cannot move outside the grid!")
        continue

    agent = new_position

    print("\nCurrent location:", agent)

    # Check for hazards
    if agent == PIT:
        print("GAME OVER! Agent fell into a PIT.")
        break

    if agent == WUMPUS:
        print("GAME OVER! Agent encountered the WUMPUS.")
        break

    if agent == EXIT:
        print("SUCCESS! Agent reached the EXIT.")
        break

    # Get percepts and perform inference
    update_knowledge(agent)

    display_world()
```
<h1>Sample Input and Output:</h1>
<hr>

![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/8696111a-a4a7-47cb-ba4b-43a4ef88573f)
![image](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/4be5bf06-79fa-4fa0-9334-38a33f06060b)

## OUTPUT:
<img width="682" height="781" alt="image" src="https://github.com/user-attachments/assets/df8e4c4e-985f-462d-bc9e-6bec8e468577" />
<img width="805" height="777" alt="image" src="https://github.com/user-attachments/assets/f251db4e-6e97-43cf-9927-46f31a3b3a9d" />
<img width="906" height="782" alt="image" src="https://github.com/user-attachments/assets/d5eaed89-eb11-4534-abfa-82813abec421" />
<img width="1077" height="755" alt="image" src="https://github.com/user-attachments/assets/38925830-debb-4d42-8dce-a66da97a6b48" />
<img width="350" height="376" alt="image" src="https://github.com/user-attachments/assets/2a41e655-b3ab-42a0-86ee-b5c6d3fd0465" />

## RESULT:
Thus the implementation of the Wumpus World Problem using Propositional Logic is executed successfully.


