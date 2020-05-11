| **Table of contents**                	|
|--------------------------------------	|
| **[Опис ADT](#descr)**               	|
| --->[_Maze ADT_](#maze)              	|
| --->[_QLearner_](#qlearner)          	|
| --->[_QAgent_](#qagent)              	|
| --->[_AStar_](#astar)                	|
| --->[_`_`CellNode_](#cellnode)       |
| --->[_BackgroundProcessor_](#bgproc) 	|

<a name="descr"/>

# Опис ADT

<a name="maze"/>

## Maze ADT

Абстрактний тип даних для представлення лабіринту.

### Data:

Будь-які числа (int, float), стрічка, matplotlib.pyplot.plot об’єкт, Pillowe.Image об’єкт, QLearner об’єкт, AStar об’єкт

### Operations:

•	`Maze(name: str = None, size: tuple = (0, 0), array: list = None, **kwargs) `

Створити новий об’єкт цього типу.

•	`_search_endpoints()`

Визначити стартову та кінцеву позиції в лабіринті.

•	`Maze.from_api(name: str, dimensions: tuple = (10, 10),
                    algo: str = "Recursive Backtracker",
                    solution_len: int = None, maze_id=None)`

Створити новий об’єкт типу на базі даних, повернених API.

•	`save_to_database()`

Зберегти лабіринт в базі даних.

•	`find_optimal_route()`

Знайти оптимальний шлях в лабіринті (з використанням AStar).

•	`find_q_data()`

Отримати дані про складність від QLearner.

•	`Maze.read_from_database(name: str)`

Сконструювати новий об’єкт типу за інформацією, отриманою з бази даних.

•	`Maze._graph_to_array(graph: dict, dimensions: (int, int), start: dict, finish: dict) `

Перетворити словник з даними на масив.

•	`_scale(*args: str, adder=0)`

Перетворити стрічку у число з коефіцієнтами розтягнення та зміщення.

•	`_get_coords(cls, pos_node: dict) `

Отримати координати зі словника з даними про позицію.

•	`Maze.get_node_neighbours(node: dict)`

Отримати дані про сусідні клітинки графа лабіринту (словник) для певної вершини графа (словник).

<a name="qlearner"/>

## QLearner ADT

Абстрактний тип даних для представлення навчальної системи для проходження лабіринтів.

### Data:

Будь-які числа (int, float), matplotlib.pyplot.plot об’єкт, Pillowe.Image об’єкт, QAgent об’єкт

### Operations:

•	`QLearner(maze: Maze, episodes: int)`

Створити новий об’єкт на основі даних певного лабіринту.

•	`train(learning_rate: int, discount: int)`

Тренувати систему Q Learning для отримання даних щодо складності лабіринту.

<a name="qagent"/>

## QAgent ADT

Абстрактний тип даних для представлення агента  у навчальній системи для проходження лабіринтів.

### Data:

Будь-які числа (int, float)

### Operations:

•	`QAgent(x: int, y: int)`

Створити нового агента у певнй позиції.

•	` position()`

Отримати позицію агента у системі в певний момент часу.

•	`__repr__()`

Отримати офіційну стрічку для представлення агента.

•	`move(x: int, y: int)`

Змінити позицію агента на вказану.

•	`action(choice: int)`

Обрати позицію для `move` згідно із вказаним параметром.

<a name="astar"/>

## AStar ADT

Абстрактний тип даних для пошуку та представлення оптимального шляху у лабіринті.

### Data:

Будь-які числа (int, float), _CellNode об’єкт

### Operations:

•	`AStar(maze)`

Створити новий об’єкт на основі даних з лабіринту.

•	` _calc_heuristic(cell: _CellNode) `

Обчислити приблизну відстань до виходу з лабіринту для поточної вершини.

•	`_is_valid_pos(pos_i: int, pos_ii: int) `

Перевірити, чи позиція є дозволеним ходом.

•	`_is_final(cell: _CellNode) `

Перевірити, чи дана вершина є виходом.

•	`_generate_children(cell: _CellNode) `

Почергово повертати усіх нових сусідів даної вершини.

•	`_build_path(cell: _CellNode) `

Побудувати шлях з даної вершини до входу.

•	`search_path()`

Знайти оптимальний шлях до виходу з лабіринту.

<a name="cellnode"/>

## `_`CellNode ADT

Абстрактний тип даних представлення вузла в AStar.

### Data:

Будь-які числа (int, float), _CellNode об’єкт

### Operations:

•	`_CellNode(data: (int, int), parent: _CellNode) `

Створити новий вузол, який має в собі позицію та посилання на минулий (батьківський) вузол.

•	` __eq__(other: _CellNode) `

Порівняти два вузла за позиціями, які у них містяться.

•	`__repr__()`

Отримати офіційну стрічку для представлення вузла.

<a name="bgproc"/>

## BackgroundProcessor ADT

Абстрактний тип даних для обробки даних окремих лабіринтів.

### Data:

Queue, Maze

### Operations:

•	`BackgroundProcessor (queue: Queue)`

Створити новий об’єкт типу на основі даних черги.

•	`run()`

Очікувати появи необроблених лабіринтів у черзі.

•	`process_maze(maze: Maze)`

Обробити лабіринт (отримати усі потрібні для аналізу дані та зберегти у базі даних).
