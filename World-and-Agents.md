
The game takes place in a world consisting of a rectangular grid of M xN cells. Some cells are occupied by walls.
The game starts with two agents and ends when both are dead. Each agent occupies two grid cells. In each perception-action cycle, the agent can move to a free adjacent cell or stay in the current cell. Adjacent cells are those reachable in vertical (north/south) or horizontal (east/west) movement. The agent does not move in diagonal. The agent dies if it hits a wall.
The world is toroidal. This means that, when an agent crosses one edge of the grid, it will appear immediately near the opposite edge.
The world also contains food, which the agent needs to eat in order to continue living. Each piece of food is located in a particular cell. There are two types of food:

* moving food - It’s red and moves randomly from cell to cell. Moving food is required for an agent to have physical energy.

* static food - It’s blue and does not move. Static food is required for an agent to have mental energy.

When an agent enters a cell with food, the agent automatically eats it, i.e., the food dissap- pears and the agent absorbs its nutrients. New food will emerge in another cell randomly.
The agent gets a map of the world in the beginning of the game. This map identifies the size of the world and the cells with walls. Additionally, in each cycle, the agent gets information on its own location as well as the location of food pieces in its neighborhood. Therefore, the agent has local vision and cannot see all pieces of food currently existing in the world.

The body of each agent occupies two cells, with the same colors as the nutrients. The intensity of these colors is proportional to the amount of nutrients. For instance, a light blue color means that the agent is low in type S nutrients.
Each agent starts with a stock of 1000 units of type M nutrient and 1000 units of type S nutrient. Each piece of moving food provides 100 additional units of nutrient M. Each piece of static food provides 100 additional units of nutrient S. However, the agent cannot accumulate more than 2000 units of each nutrient. (These parameters may be adjusted later.) Nutrients eaten beyond this limit are lost. If the agent runs out of either of the nutrients, the agent dies.

The goal is to maximize the sum of agent lifetimes. The lifetime is the number of cycles during which the agent is alive.
In order to live longer, the agents can cooperate. They can exchange information regarding their locations and/or the locations of pieces of food. In addition, when the agents are in adjacent cells, the nutrients are redistributed between them in order to reduce nutritional imbalances in each.
Agents actions consume nutrients of type M. Not moving (staying in the current cell) also consumes type M nutrients. The time spent in thinking/deciding will consume type S nutrients. Sending messages also consumes type S nutrients.

Finally, agents have a biological clock. As they get older, they will tend to consume more and more nutrients to do the same actions. Eventually, they will die, but they want to live for as long as possible.


![](https://i.imgur.com/59Ge4i3.png)


