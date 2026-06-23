# Breadth-First Search

Цей проєкт показує, як реалізувати пошук у ширину, або BFS, мовою Python.

BFS використовується для обходу графа по рівнях: спочатку перевіряються найближчі вершини, потім вершини, які знаходяться далі. Через це алгоритм добре підходить для пошуку найкоротшого шляху в незваженому графі.

## Як запустити програму

У терміналі потрібно перейти в папку проєкту і виконати команду:

```powershell
py main.py
```

Якщо команда `py` не працює, можна спробувати:

```powershell
python main.py
```

## Як представлений граф

У файлі `main.py` граф збережений як список суміжності:

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D", "E"],
    "C": ["A", "F"],
    "D": ["B"],
    "E": ["B", "F"],
    "F": ["C", "E"],
}
```

Ключ словника - це вершина графа.
Значення - це список сусідніх вершин.

Наприклад:

```python
"A": ["B", "C"]
```

Це означає, що з вершини `A` можна перейти у вершини `B` і `C`.

## Як реалізований BFS

Основна функція обходу:

```python
def bfs(graph, start):
    visited = set()
    queue = deque([start])
    order = []

    visited.add(start)

    while queue:
        vertex = queue.popleft()
        order.append(vertex)

        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order
```

У реалізації використовуються:

- `visited` - множина вже відвіданих вершин;
- `queue` - черга вершин, які потрібно обробити;
- `order` - порядок обходу графа.

Алгоритм бере першу вершину з черги, додає її в результат, перевіряє її сусідів і додає нові вершини в кінець черги.

## Як знайти найкоротший шлях

Для пошуку найкоротшого шляху використовується функція:

```python
def shortest_path_bfs(graph, start, goal):
    visited = {start}
    queue = deque([(start, [start])])

    while queue:
        vertex, path = queue.popleft()

        if vertex == goal:
            return path

        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))

    return None
```

Вона зберігає не тільки вершину, а й шлях до неї. Коли алгоритм доходить до потрібної вершини, він повертає знайдений шлях.

## Приклад результату

Після запуску програма виведе приблизно такий результат:

```text
Порядок обходу BFS від вершини A: A -> B -> C -> D -> E -> F
Найкоротший шлях від A до F: A -> C -> F
```

## Як змінити приклад

Щоб перевірити інший граф, потрібно змінити словник `graph` у файлі `main.py`.

Щоб змінити початкову або кінцеву вершину, потрібно змінити ці змінні:

```python
start_vertex = "A"
finish_vertex = "F"
```

Наприклад:

```python
start_vertex = "B"
finish_vertex = "F"
```

Після цього програма знайде обхід і найкоротший шлях уже для нових вершин.
