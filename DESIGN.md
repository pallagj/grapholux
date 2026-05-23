# Grapholux

**An algorithmic sandbox where you define objects, write operations, and watch them execute -- step by step, fully visualized, automatically.**

Grapholux is not a tool for one specific domain. It is a general-purpose environment where any data structure can be created, any algorithm can be written against it, and every mutation is automatically captured and visualized in a timeline. State machines, graphs, lists, trees, matrices -- they all live in the same framework.

The key principles:

1. **Nothing is hardcoded.** Object types, operations, algorithms -- everything is defined in a DSL that the user can read and edit.
2. **Visualization is automatic.** The system watches for mutations on visual objects and creates timeline frames. No annotations, no manual markers.
3. **Operations have preconditions.** Every operation declares what it needs. The system checks these in real time and shows which are met and which are not. If an operation can't run, it tells you exactly why and what to do about it.
4. **Offline-first PWA.** Everything runs in the browser. No server. Installable on desktop and mobile.

---

## Table of Contents

1. [Core Concepts](#1-core-concepts)
2. [The DSL Language](#2-the-dsl-language)
3. [Type System](#3-type-system)
4. [Object Definitions](#4-object-definitions)
5. [Operations and Preconditions](#5-operations-and-preconditions)
6. [Simulations and Automatic Visualization](#6-simulations-and-automatic-visualization)
7. [The Visualization Engine](#7-the-visualization-engine)
8. [Renderers](#8-renderers)
9. [The UI](#9-the-ui)
10. [Built-in Library](#10-built-in-library)
11. [Persistence and Sharing](#11-persistence-and-sharing)
12. [Tech Stack](#12-tech-stack)
13. [Architecture](#13-architecture)
14. [DSL Grammar (Formal)](#14-dsl-grammar-formal)
15. [Example Walkthroughs](#15-example-walkthroughs)

---

## 1. Core Concepts

The system has four fundamental building blocks:

### Objects

An object is an instance of a type. Types can be primitive (`Number`, `String`, `Boolean`) or structural (`Graph`, `StateMachine`, `List<T>`, `Tree`, `Matrix`, etc.). Structural types are "visual" -- the system knows how to render them.

Every object has **state**. A `Graph` has nodes and edges. A `StateMachine` has states, transitions, a current state, and a tape. A `List` has elements and optionally a cursor position.

### Operations

An operation is a function that takes one or more objects and produces a new object (or modifies one in place). Operations are written in the DSL. They can be one-shot transforms (like `minimize` which takes a state machine and returns a minimized one) or step-by-step simulations (like `bfs` which walks through a graph).

### Preconditions

Every operation can declare preconditions -- boolean expressions that must be true before the operation can execute. For example, `minimize` requires the machine to be deterministic, complete, and epsilon-free. The system evaluates these in real time and shows the user:

- Which preconditions are satisfied (green)
- Which are not (red, with an explanation)
- Which operation could fix a failed precondition (e.g., "run `epsilonFree` first")

### Frames

A frame is a snapshot of all visual objects at a point in time during a simulation. The system generates frames automatically whenever a visual object's state changes. The user can step through frames forward and backward, play them as an animation, or jump to any specific frame.

---

## 2. The DSL Language

The DSL is designed to feel familiar to anyone who has seen pseudocode or TypeScript/Python, while being simple enough to parse and interpret in the browser. It is not a general-purpose programming language -- it is specifically designed for defining data structures, expressing algorithms, and enabling visualization.

### Design Goals

- **Readable by students.** Someone in a CS course should be able to read and modify algorithms without learning a new paradigm.
- **No visualization syntax.** The language has zero keywords or annotations related to visualization. That part is fully automatic.
- **Strongly typed.** The system knows the type of every variable. This enables both error checking and automatic visualization bindings.
- **Declarative object definitions.** Creating a graph or state machine should feel like writing it on a whiteboard, not calling constructors.

### Variables

```
let x = 42
let name = "hello"
let flag = true
let items = [1, 2, 3]
let unique = {1, 2, 3}
let pairs = { "a": 1, "b": 2 }
```

Variables are immutable by default. Use `var` for mutable:

```
var counter = 0
counter = counter + 1
```

### Control Flow

```
if condition {
  // ...
} else if otherCondition {
  // ...
} else {
  // ...
}

while condition {
  // ...
}

for item in collection {
  // ...
}

for i in 0..10 {
  // ...
}
```

### Functions

```
fn gcd(a: Number, b: Number) -> Number {
  if b == 0 {
    return a
  }
  return gcd(b, a % b)
}

fn max(a: Number, b: Number) -> Number {
  return if a > b then a else b
}
```

### Expressions

```
// Arithmetic
let x = 2 + 3 * 4

// Comparison
let isEqual = a == b
let isGreater = a > b

// Logical
let both = a and b
let either = a or b
let nope = not a

// Ternary
let result = if condition then valueA else valueB

// Member access
let first = list[0]
let value = map["key"]
let neighbors = graph.neighbors(node)

// Lambda
let doubled = list.map(x => x * 2)
let evens = list.filter(x => x % 2 == 0)
```

### Comments

```
// Single line comment

/* 
  Multi-line comment
*/
```

---

## 3. Type System

### Primitive Types

| Type | Description | Examples |
|------|------------|---------|
| `Number` | Integer or floating point | `42`, `3.14`, `-1` |
| `String` | Text | `"hello"`, `"q0"` |
| `Boolean` | True or false | `true`, `false` |
| `Infinity` | Positive infinity | `Infinity` |

### Collection Types

| Type | Description | Literal |
|------|------------|---------|
| `List<T>` | Ordered, indexed | `[1, 2, 3]` |
| `Set<T>` | Unordered, unique | `{1, 2, 3}` |
| `Map<K, V>` | Key-value pairs | `{"a": 1, "b": 2}` |
| `Stack<T>` | LIFO | `Stack { 1, 2, 3 }` |
| `Queue<T>` | FIFO | `Queue { 1, 2, 3 }` |

### Structural Types (Visual)

These are the core data structures that the system knows how to visualize. Each one is a "visual type" -- when it appears in a simulation, the visualization engine tracks its mutations and renders it.

| Type | Description | Visual Renderer |
|------|------------|----------------|
| `Graph` | Undirected graph | Node-edge diagram |
| `DirectedGraph` | Directed graph | Node-edge diagram with arrows |
| `WeightedGraph` | Graph with edge weights | Node-edge diagram with weight labels |
| `StateMachine` | Finite automaton (DFA/NFA) | State diagram + tape |
| `PushdownMachine` | Pushdown automaton | State diagram + input tape + stack |
| `TuringMachine` | Turing machine | State diagram + tape with head |
| `Tree` | General tree | Tree layout |
| `BinaryTree` | Binary tree | Binary tree layout |
| `Matrix` | 2D grid of values | Grid/table |

### Node and Edge Types

Graphs and automata use `Node` and `Edge` as element types:

```
// Node is essentially a named entity
let n = Node("A")

// Edges connect nodes
let e = Edge(A, B)            // unweighted
let e = Edge(A, B, weight: 5) // weighted
```

### Type Inference

The DSL infers types from context:

```
let g = Graph { nodes: [A, B, C], edges: [A -- B, B -- C] }
// g is Graph, A/B/C are Node

let dist = Map<Node, Number> {}
// dist is Map<Node, Number>

for node in g.nodes {
  // node is inferred as Node
}
```

### Type Properties and Methods

Every type has built-in properties and methods that operations and preconditions can use.

**Graph / DirectedGraph / WeightedGraph:**
```
g.nodes            -> Set<Node>
g.edges            -> Set<Edge>
g.nodeCount        -> Number
g.edgeCount        -> Number
g.neighbors(node)  -> Set<Node>
g.degree(node)     -> Number
g.hasEdge(a, b)    -> Boolean
g.isConnected()    -> Boolean
g.isCyclic()       -> Boolean
g.isDirected()     -> Boolean
g.isWeighted()     -> Boolean
g.addNode(node)    -> void (mutation)
g.addEdge(a, b)    -> void (mutation)
g.removeNode(node) -> void (mutation)
g.removeEdge(a, b) -> void (mutation)
```

**StateMachine:**
```
m.states           -> Set<Node>
m.alphabet         -> Set<String>
m.init             -> Node
m.accept           -> Set<Node>
m.transitions      -> Map<(Node, String), Set<Node>>
m.isDeterministic()    -> Boolean
m.isComplete()         -> Boolean
m.hasEpsilon()         -> Boolean
m.currentState         -> Node (simulation)
m.tape                 -> List<String> (simulation)
m.headPosition         -> Number (simulation)
m.delta(state, char)   -> Set<Node>
```

**List\<T\>:**
```
list.size          -> Number
list.isEmpty()     -> Boolean
list[index]        -> T
list.add(item)     -> void
list.remove(index) -> void
list.contains(item)-> Boolean
list.indexOf(item) -> Number
list.sort(cmp?)    -> void
list.reverse()     -> void
list.map(fn)       -> List<U>
list.filter(fn)    -> List<T>
list.reduce(fn, init) -> U
```

**Set\<T\>:**
```
set.size           -> Number
set.isEmpty()      -> Boolean
set.add(item)      -> void
set.remove(item)   -> void
set.contains(item) -> Boolean
set.union(other)   -> Set<T>
set.intersect(other) -> Set<T>
set.difference(other) -> Set<T>
```

**Map\<K, V\>:**
```
map.size           -> Number
map.isEmpty()      -> Boolean
map[key]           -> V
map.set(key, val)  -> void
map.has(key)       -> Boolean
map.delete(key)    -> void
map.keys()         -> Set<K>
map.values()       -> List<V>
```

**Stack\<T\>:**
```
stack.size         -> Number
stack.isEmpty()    -> Boolean
stack.push(item)   -> void
stack.pop()        -> T
stack.peek()       -> T
```

**Queue\<T\>:**
```
queue.size         -> Number
queue.isEmpty()    -> Boolean
queue.enqueue(item)-> void
queue.dequeue()    -> T
queue.peek()       -> T
```

**Tree / BinaryTree:**
```
tree.root          -> TreeNode
tree.size          -> Number
tree.height        -> Number
tree.isBalanced()  -> Boolean
// TreeNode:
node.value         -> T
node.children      -> List<TreeNode>  // Tree
node.left          -> TreeNode?       // BinaryTree
node.right         -> TreeNode?       // BinaryTree
node.parent        -> TreeNode?
```

**Matrix:**
```
matrix.rows        -> Number
matrix.cols        -> Number
matrix[i][j]       -> Number
matrix.transpose() -> Matrix
matrix.determinant() -> Number
```

---

## 4. Object Definitions

Objects are defined using a declarative syntax that feels like writing on a whiteboard.

### Graph

```
let g = Graph {
  nodes: [A, B, C, D, E]
  edges: [
    A -- B
    B -- C
    C -- D
    D -- E
    E -- A
    A -- C
  ]
}
```

### Weighted Graph

```
let g = WeightedGraph {
  nodes: [A, B, C, D]
  edges: [
    A --(4)--> B
    A --(2)--> C
    B --(5)--> D
    C --(1)--> D
    D --(3)--> A
  ]
}
```

The `--(...)--> ` syntax denotes a directed weighted edge. For undirected:

```
A --(4)-- B    // undirected, weight 4
A --(4)--> B   // directed, weight 4
```

### State Machine (DFA/NFA)

```
let m = StateMachine {
  states: [q0, q1, q2]
  alphabet: [a, b]
  init: q0
  accept: [q2]
  transitions: [
    q0 --a--> q1
    q0 --b--> q0
    q1 --a--> q2
    q1 --b--> q0
    q2 --a--> q2
    q2 --b--> q2
  ]
}
```

For NFA (multiple targets from same state+char):
```
let nfa = StateMachine {
  states: [q0, q1, q2]
  alphabet: [a, b]
  init: q0
  accept: [q2]
  transitions: [
    q0 --a--> q0
    q0 --a--> q1    // nondeterministic: q0 on 'a' goes to both q0 and q1
    q1 --b--> q2
  ]
}
```

For epsilon transitions, use `eps`:
```
q0 --eps--> q1
```

### Pushdown Machine

```
let pda = PushdownMachine {
  states: [q0, q1, q2]
  alphabet: [a, b]
  stackAlphabet: [Z, A]
  init: q0
  accept: [q2]
  initStack: Z
  transitions: [
    q0, a, Z -> push(A), q0
    q0, a, A -> push(A), q0
    q0, b, A -> pop, q1
    q1, b, A -> pop, q1
    q1, eps, Z -> nop, q2
  ]
}
```

### Turing Machine

```
let tm = TuringMachine {
  states: [q0, q1, q2, qAccept, qReject]
  alphabet: [0, 1, _]
  init: q0
  accept: [qAccept]
  reject: [qReject]
  blank: _
  transitions: [
    q0, 0 -> write 1, move R, goto q1
    q0, 1 -> write 0, move R, goto q1
    q0, _ -> write _, move R, goto qAccept
    q1, 0 -> write 0, move R, goto q1
    q1, 1 -> write 1, move R, goto q1
    q1, _ -> write _, move L, goto q2
    q2, 0 -> write 1, move L, goto q0
    q2, 1 -> write 0, move L, goto q0
  ]
}
```

### List / Array

```
let numbers = [64, 34, 25, 12, 22, 11, 90]
```

### Binary Tree

```
let bst = BinaryTree {
  root: 50
  left: {
    root: 30
    left: { root: 20 }
    right: { root: 40 }
  }
  right: {
    root: 70
    left: { root: 60 }
    right: { root: 80 }
  }
}
```

### Matrix

```
let m = Matrix [
  [1, 2, 3]
  [4, 5, 6]
  [7, 8, 9]
]
```

---

## 5. Operations and Preconditions

### Defining an Operation

An operation is a named function with typed parameters, optional preconditions, and a body.

```
operation complement(m: StateMachine) -> StateMachine
  requires m.isDeterministic()   :: "Machine must be deterministic"
  requires m.isComplete()        :: "Machine must be complete"
{
  let result = m.clone()
  result.accept = result.states.difference(result.accept)
  return result
}
```

The `requires` clauses are preconditions. The string after `::` is the human-readable explanation shown in the UI when the precondition fails.

### Precondition Chains

Operations can reference each other to form dependency chains. The system can suggest a resolution path:

```
operation epsilonFree(m: StateMachine) -> StateMachine
  requires m.hasEpsilon() :: "Machine must have epsilon transitions to remove"
{ ... }

operation complete(m: StateMachine) -> StateMachine
  requires not m.hasEpsilon() :: "Remove epsilon transitions first (run epsilonFree)"
{ ... }

operation determine(m: StateMachine) -> StateMachine
  requires m.isComplete()        :: "Machine must be complete (run complete)"
  requires not m.hasEpsilon()    :: "Remove epsilon transitions first (run epsilonFree)"
{ ... }

operation minimize(m: StateMachine) -> StateMachine
  requires m.isDeterministic()   :: "Machine must be deterministic (run determine)"
  requires m.isComplete()        :: "Machine must be complete (run complete)"
  requires not m.hasEpsilon()    :: "Remove epsilon transitions first (run epsilonFree)"
{ ... }
```

When the user tries to minimize an NFA with epsilon transitions, the UI shows:

```
minimize
  [x] isDeterministic  -> "Run determine first"
  [x] isComplete       -> "Run complete first"  
  [x] hasEpsilon       -> "Run epsilonFree first"
  
  Suggested path: epsilonFree -> complete -> determine -> minimize
```

The system can infer this resolution path automatically by looking at which operations would satisfy each failed precondition.

### Multi-Object Operations

Operations can take multiple objects:

```
operation union(m1: StateMachine, m2: StateMachine) -> StateMachine
  requires m1.isDeterministic()  :: "First machine must be deterministic"
  requires m2.isDeterministic()  :: "Second machine must be deterministic"
  requires m1.isComplete()       :: "First machine must be complete"
  requires m2.isComplete()       :: "Second machine must be complete"
{ ... }

operation intersect(m1: StateMachine, m2: StateMachine) -> StateMachine
  requires m1.isDeterministic()  :: "First machine must be deterministic"
  requires m2.isDeterministic()  :: "Second machine must be deterministic"
  requires m1.isComplete()       :: "First machine must be complete"
  requires m2.isComplete()       :: "Second machine must be complete"
{ ... }
```

### Parameter Operations

Some operations take additional parameters beyond the primary object:

```
operation simulate(m: StateMachine, input: String) -> Boolean
{ ... }

operation shortestPath(g: WeightedGraph, source: Node, target: Node) -> List<Node>
  requires g.isWeighted()              :: "Graph must be weighted"
  requires g.allWeightsNonNegative()   :: "All weights must be non-negative"
  requires source in g.nodes           :: "Source must be a node in the graph"
  requires target in g.nodes           :: "Target must be a node in the graph"
{ ... }
```

### Operation UI Behavior

In the UI, when a user selects an object (e.g., a state machine), the right side shows:

1. **Available operations** -- all operations whose first parameter matches the object's type
2. **Precondition status** -- green/red for each precondition of each operation
3. **Resolution suggestions** -- if preconditions fail, which operations to run first
4. **Execute button** -- enabled only when all preconditions pass
5. **Parameter inputs** -- for operations that take extra parameters (e.g., input string for simulate)

Clicking "Execute" either:
- (For operations) runs instantly and shows the result as a new object
- (For simulations) enters simulation mode with timeline controls

---

## 6. Simulations and Automatic Visualization

### What is a Simulation?

A simulation is a special kind of operation declared with the `simulation` keyword. The difference:

| | Operation | Simulation |
|---|-----------|------------|
| **Execution** | Runs instantly | Runs step-by-step |
| **Result** | Returns a new object | Modifies objects in place, produces timeline |
| **Visualization** | Before/after | Every mutation is a frame |
| **User interaction** | Click and done | Play, pause, step, rewind |

### Declaring a Simulation

```
simulation bfs(g: Graph, start: Node) -> List<Node>
  requires start in g.nodes :: "Start node must be in the graph"
{
  var visited = Set<Node> {}
  var queue = Queue<Node> {}
  var result = List<Node> {}

  queue.enqueue(start)

  while not queue.isEmpty() {
    let current = queue.dequeue()

    if visited.contains(current) {
      continue
    }

    visited.add(current)
    result.add(current)

    for neighbor in g.neighbors(current) {
      if not visited.contains(neighbor) {
        queue.enqueue(neighbor)
      }
    }
  }

  return result
}
```

This looks like a normal function. There are no visualization annotations. The system automatically generates frames.

### How Automatic Frame Generation Works

The DSL runtime wraps every visual object and every collection that references visual objects in a **reactive proxy**. When any of these are mutated, a frame is generated.

**Step 1: Identify visual objects.**
At the start of a simulation, the runtime identifies all variables of visual types (`Graph`, `StateMachine`, `List`, `Set`, `Map`, `Queue`, `Stack`, `Tree`, `Matrix`).

**Step 2: Wrap in proxies.**
Each visual variable gets a proxy that intercepts mutations (`add`, `remove`, `set`, `push`, `pop`, `enqueue`, `dequeue`, etc.).

**Step 3: Batch mutations into frames.**
The runtime groups mutations by "logical step." A logical step is one iteration of the innermost loop body, or one top-level statement if not in a loop. All mutations within one logical step become a single frame.

This means in BFS, one frame = one iteration of the `while` loop. Within that iteration, `queue.dequeue()`, `visited.add(current)`, `result.add(current)`, and `queue.enqueue(neighbor)` all happen in the same frame. This is usually what you want -- each frame represents one meaningful step of the algorithm.

**Step 4: Record frame data.**
Each frame records:
- A **snapshot** of all visual objects' states
- A **diff** from the previous frame (what changed)
- A **label** generated from the diff (e.g., "Visit node C, enqueue D and E")
- A **line number** pointing to the DSL source line that triggered the frame

**Step 5: Allow stepping.**
The user can:
- **Play** -- animate through frames at a chosen speed
- **Pause** -- stop at current frame
- **Step forward** -- advance one frame
- **Step backward** -- rewind one frame
- **Jump** -- click on any frame in the timeline to jump there
- **Scrub** -- drag a slider to scrub through the timeline

### Granularity Control

Sometimes "one loop iteration = one frame" is too coarse or too fine. The user can adjust granularity:

- **Statement level**: Every mutation is its own frame (finest)
- **Step level**: One loop iteration = one frame (default)
- **Block level**: One top-level block = one frame (coarsest)

This is a UI control, not a language feature. The DSL code stays the same.

### Nested Simulations

A simulation can call another simulation. The inner simulation's frames are nested within the outer simulation's timeline:

```
simulation dijkstra(g: WeightedGraph, source: Node) -> Map<Node, Number> {
  var dist = Map<Node, Number> {}
  var prev = Map<Node, Node> {}
  var visited = Set<Node> {}

  for node in g.nodes {
    dist[node] = Infinity
  }
  dist[source] = 0

  while visited.size < g.nodes.size {
    let u = g.nodes
      .filter(n => not visited.contains(n))
      .minBy(n => dist[n])

    visited.add(u)

    for (v, w) in g.weightedNeighbors(u) {
      if dist[u] + w < dist[v] {
        dist[v] = dist[u] + w
        prev[v] = u
      }
    }
  }

  return dist
}
```

### Simulation for Turing Machine

```
simulation run(m: TuringMachine, input: String) -> String
{
  m.tape = input.chars()
  m.head = 0
  m.state = m.init

  while m.state not in m.accept and m.state not in m.reject {
    let char = m.tape[m.head]
    let rule = m.delta(m.state, char)

    m.tape[m.head] = rule.write
    m.state = rule.nextState

    if rule.move == R {
      m.head = m.head + 1
      if m.head >= m.tape.size {
        m.tape.add(m.blank)
      }
    } else if rule.move == L {
      m.head = m.head - 1
    }
  }

  return m.tape.join("")
}
```

Each iteration of the `while` loop is one frame. The visualization shows:
- The state diagram with the current state highlighted
- The tape with the head position marked
- The transition that was applied

---

## 7. The Visualization Engine

### Architecture

```
                       DSL Runtime
                           |
                     Mutation Events
                           |
                    Frame Generator
                           |
                     Frame Timeline
                           |
                  Visualization Engine
                     /    |    \
              Renderer  Renderer  Renderer
              (Graph)   (Tape)   (List)
```

### Mutation Events

The reactive proxy system emits events:

```
{
  type: "mutation",
  target: "visited",           // variable name
  targetType: "Set<Node>",     // variable type
  operation: "add",            // what happened
  args: ["C"],                 // arguments
  oldValue: {"A", "B"},        // state before
  newValue: {"A", "B", "C"},   // state after
  sourceFile: "bfs.glx",       // DSL file
  sourceLine: 14               // line number
}
```

### Frame Structure

```
{
  frameIndex: 5,
  label: "Visit node C",
  mutations: [ ... ],          // list of mutation events in this frame
  snapshots: {                 // full state of all visual objects
    "g": { nodes: [...], edges: [...] },
    "visited": ["A", "B", "C"],
    "queue": ["D", "E"],
    "result": ["A", "B", "C"]
  },
  highlightLine: 14            // which DSL line to highlight
}
```

### Visual Bindings (Automatic)

The engine automatically detects relationships between variables and visual objects:

**Rule 1: Collection of Nodes on a Graph.**
If a `Set<Node>` or `List<Node>` exists where the Nodes come from a Graph, those nodes are highlighted on the graph.

Example: `var visited = Set<Node> {}` where nodes are from `g`. The visited nodes are highlighted in the graph renderer.

**Rule 2: Map from Node to Value on a Graph.**
If a `Map<Node, Number>` exists, the values are shown as labels on the nodes.

Example: `var dist = Map<Node, Number> {}` shows distance values on each node.

**Rule 3: Current element.**
If a scalar variable holds a `Node`, it gets special highlighting (brighter, outlined).

Example: `let current = queue.dequeue()` highlights `current` as the "active" node.

**Rule 4: Auxiliary data structures get their own panel.**
Collections that don't directly map onto the primary visual object get their own renderer.

Example: A `Queue<Node>` is shown as a horizontal queue visualization below the graph.

### Color Scheme

The system assigns colors automatically by variable name and role:

| Role | Color | Detected by |
|------|-------|------------|
| Primary/current element | Blue (accent) | Scalar variable of Node type |
| Visited/processed | Green | Variable named "visited", "done", "processed", or Set that only grows |
| Pending/queued | Yellow/orange | Variable named "queue", "frontier", "open", or Queue/Stack type |
| Path/result | Purple | Variable named "path", "result", or final return value |
| Rejected/removed | Red | Variable named "rejected", or elements removed from sets |
| Neutral/unvisited | Gray | Default for untouched elements |

The user can override these colors in the UI. But the defaults should be good enough 90% of the time.

---

## 8. Renderers

Each visual type has a renderer -- a React component that knows how to draw it.

### Graph Renderer

Uses React Flow (@xyflow/react) for interactive node-edge diagrams.

**Features:**
- Drag and drop nodes
- Automatic layout (force-directed, hierarchical, circular)
- Edge labels (weights, transition labels)
- Node highlighting (color, size, border)
- Edge highlighting (color, thickness, animation)
- Directed arrows or undirected lines
- Self-loops
- Multiple edges between same nodes
- Zoom, pan, fit-to-view
- Mini-map

**Used for:** `Graph`, `DirectedGraph`, `WeightedGraph`, `StateMachine`, `PushdownMachine`, `TuringMachine` (state diagram part)

### Tape Renderer

A horizontal strip of cells, each containing one character/symbol.

**Features:**
- Head position indicator (arrow or highlight)
- Current read/write highlighted
- Scrollable if tape is long
- Stack mode (vertical, for PushdownMachine)

**Used for:** `TuringMachine` tape, `PushdownMachine` input tape and stack, `StateMachine` input tape

### List / Array Renderer

Horizontal or vertical cells with indices.

**Features:**
- Index labels
- Element values
- Highlighted elements (e.g., being compared, being swapped)
- Swap animation
- Cursor position indicator
- Sorted/unsorted region markers

**Used for:** `List<T>`, sorting algorithms

### Tree Renderer

Hierarchical layout.

**Features:**
- Automatic tree layout (top-down)
- Node values as labels
- Highlighted nodes (visited, current, etc.)
- Edge highlighting for traversal path
- Expandable/collapsible subtrees
- Balance indicator (height of subtrees)

**Used for:** `Tree`, `BinaryTree`

### Matrix Renderer

Grid of cells.

**Features:**
- Row and column headers
- Cell values
- Highlighted cells (being accessed, being modified)
- Color gradient for values (heatmap mode)
- Row/column highlighting

**Used for:** `Matrix`, transition tables

### Set Renderer

Bubble visualization.

**Features:**
- Elements as bubbles/chips
- Add/remove animation
- Intersection/union visualization (Venn diagram mode)

**Used for:** `Set<T>` when not bound to a graph

### Queue / Stack Renderer

Horizontal (queue) or vertical (stack) sequence of cells.

**Features:**
- Enqueue/dequeue animation (queue)
- Push/pop animation (stack)
- Top/front indicator
- Size counter

**Used for:** `Queue<T>`, `Stack<T>`

### Multi-Panel Layout

When a simulation uses multiple visual types, the visualization area splits into panels:

```
+---------------------------+
|        Graph              |
|    (main visual)          |
|                           |
+---------------------------+
| Queue: [D, E, F]         |
+---------------------------+
| Visited: {A, B, C}       |
+---------------------------+
| Result: [A, B, C]        |
+---------------------------+
```

The main visual object (usually a Graph or StateMachine) gets the largest panel. Auxiliary data structures get smaller panels below or beside it. The user can resize panels or rearrange them.

---

## 9. The UI

### Overall Layout

```
+-------+---------------------------+---------------------------+
| Side  |      Code Editor          |     Visualization         |
| bar   |                           |                           |
|       |  // DSL code here         |    [Graph/Machine/...]    |
| [New] |  let g = Graph {          |                           |
| [Open]|    nodes: [A,B,C]        |         (A)---(B)         |
| [Save]|    edges: [               |          |   / |          |
| [Lib] |      A -- B               |         (C)---(D)         |
|       |      B -- C               |                           |
| Files:|    ]                      |                           |
| main  |  }                        +---------------------------+
|       |                           |     Timeline              |
|       |  simulation bfs(...) {    |  |< < [||] > >|  1x      |
|       |    ...                    |  [--*-----------]  5/20   |
|       |  }                        |  "Visit node C"           |
|       |                           +---------------------------+
|       |                           | Operations     | Props   |
|       |                           | [bfs]     [OK] | nodes:3 |
|       |                           | [dfs]     [OK] | edges:4 |
|       |                           | [dijkstra][!!] |         |
+-------+---------------------------+---------------------------+
```

### Sidebar

- **New** -- create a new project
- **Open** -- open a saved project from IndexedDB
- **Save** -- save current project
- **Library** -- browse built-in examples
- **Files** -- list of DSL files in the current project (a project can have multiple files)
- **Settings** -- theme, language, keybindings

### Code Editor

- Powered by CodeMirror 6
- Custom syntax highlighting for the Grapholux DSL
- Auto-completion for types, methods, and variable names
- Inline error markers (parse errors, type errors, failed preconditions)
- Line highlighting during simulation (shows which line is currently executing)
- Multiple tabs (multiple DSL files per project)

### Visualization Panel

- Renders the primary visual object
- Supports multiple renderers in split panels
- Interactive (drag nodes, zoom, pan)
- Responsive (resizes with the panel)

### Timeline Controls

Appears when a simulation is running:

- **Play / Pause** button
- **Step forward / Step backward** buttons
- **Speed control** (0.5x, 1x, 2x, 5x)
- **Timeline slider** (scrub to any frame)
- **Frame counter** ("Frame 5 of 20")
- **Frame label** ("Visit node C, enqueue D and E")

### Operations Panel

Shows available operations for the currently selected object:

- Operation name
- Precondition status icons (green check / red X)
- Click to expand and see precondition details
- Execute button (enabled when all preconditions pass)
- Parameter inputs for operations that need them

### Properties Panel

Shows properties of the currently selected object:

- Node count, edge count
- Is deterministic? Is complete? Has epsilon?
- Current state (during simulation)
- Any computed properties

### Themes

- **Dark theme** (default) -- dark background, syntax-highlighted code, bright visualization
- **Light theme** -- for projectors and presentations
- Follows system preference by default

### Responsive Design

- Desktop: full three-panel layout
- Tablet: stacked panels (code above, visualization below)
- Mobile: swipeable panels (code | visualization | operations)

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Ctrl+Enter` | Run operation / Start simulation |
| `Space` | Play / Pause simulation |
| `Right Arrow` | Step forward |
| `Left Arrow` | Step backward |
| `Ctrl+S` | Save project |
| `Ctrl+N` | New file |
| `Ctrl+L` | Open library |
| `Ctrl+/` | Toggle comment |
| `Ctrl+D` | Duplicate line |
| `F11` | Fullscreen visualization |

---

## 10. Built-in Library

The app ships with a library of examples organized by category. Each example includes:
- DSL source code (object definitions + operations/simulations)
- A title and short description
- Tags for searchability

### Automata Theory

| Example | Description |
|---------|------------|
| DFA: Binary Divisibility | DFA that accepts binary numbers divisible by 3 |
| NFA to DFA Conversion | NFA with epsilon, then step-by-step determination |
| State Machine Minimization | DFA with redundant states, minimization algorithm |
| Complement and Intersection | Two DFAs, complement and product construction |
| Regular Expression to NFA | Thompson's construction, step by step |
| Pushdown Automaton: Balanced Parens | PDA that accepts balanced parentheses |
| Turing Machine: Palindrome | TM that checks if input is a palindrome |
| Turing Machine: Binary Addition | TM that adds two binary numbers |
| Grammar Classification | Grammars from Chomsky hierarchy levels 0-3 |
| Grammar to State Machine | Regular grammar to equivalent NFA |

### Graph Algorithms

| Example | Description |
|---------|------------|
| BFS | Breadth-first search with visited tracking |
| DFS | Depth-first search with back edge detection |
| Dijkstra's Shortest Path | Single-source shortest path with priority queue |
| Bellman-Ford | Shortest paths with negative weights |
| Kruskal's MST | Minimum spanning tree with union-find |
| Prim's MST | Minimum spanning tree with priority queue |
| Topological Sort | DAG ordering with DFS |
| Graph Coloring | Greedy coloring algorithm |
| Strongly Connected Components | Kosaraju's or Tarjan's algorithm |
| Cycle Detection | Finding cycles in directed and undirected graphs |

### Sorting Algorithms

| Example | Description |
|---------|------------|
| Bubble Sort | Simple comparison sort, step by step |
| Selection Sort | Finding minimums, step by step |
| Insertion Sort | Building sorted portion, step by step |
| Merge Sort | Divide and conquer with merge visualization |
| Quick Sort | Partitioning with pivot selection |
| Heap Sort | Heap construction and extraction |

### Tree Algorithms

| Example | Description |
|---------|------------|
| BST Insert and Search | Binary search tree operations |
| BST Deletion | Three cases of BST deletion |
| Tree Traversals | Inorder, preorder, postorder, level-order |
| AVL Rotations | Self-balancing with rotation visualization |
| Red-Black Tree | Insertion with recoloring and rotations |

### Data Structure Operations

| Example | Description |
|---------|------------|
| Stack Operations | Push, pop, peek with visualization |
| Queue Operations | Enqueue, dequeue with visualization |
| Priority Queue | Insert and extract-min |
| Hash Table | Insert with collision resolution |

### Boolean Algebra and Logic

| Example | Description |
|---------|------------|
| Truth Table Generator | Generate truth tables for logical expressions |
| Karnaugh Map | Simplification using K-maps |
| Logic Circuit | AND, OR, NOT gates with signal propagation |

---

## 11. Persistence and Sharing

### Local Storage

Projects are saved to **IndexedDB** for offline access. Each project consists of:
- One or more DSL source files
- Project metadata (name, description, last modified)
- User settings (panel layout, theme)

Auto-save happens on every change (debounced).

### Export / Import

- **Export as JSON**: Complete project export including all source files
- **Import from JSON**: Import a previously exported project
- **Export as image**: Export current visualization as SVG or PNG

### URL Sharing

A project can be encoded into a URL hash for sharing:

```
https://grapholux.com/#/s/eyJmaWxlcyI6W3sibmFtZSI6Im1haW4...
```

The entire project state is base64-encoded in the URL. This means:
- No server needed for sharing
- Links are self-contained
- Links work offline once the app is cached

For large projects, the URL might be too long. In that case, an optional server-side short link service could be added later.

### Embed Mode

A stripped-down mode for embedding in web pages, course materials, or blog posts:

```html
<iframe src="https://grapholux.com/#/embed/..." width="800" height="600"></iframe>
```

Embed mode:
- Hides the sidebar and file list
- Shows only the code editor and visualization
- Optionally locks the code (read-only mode for demonstrations)
- Adds a "Open in Grapholux" button

---

## 12. Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Build tool | **Vite** | Fast dev server, optimized builds, excellent plugin ecosystem |
| Framework | **React 19** | Component model, hooks, concurrent features |
| Language | **TypeScript 5** | Type safety for the app code (not the DSL) |
| Styling | **Tailwind CSS 4** | Utility-first, fast, small bundle |
| Components | **shadcn/ui** | Beautiful, accessible, customizable components (not a dependency -- copied into project) |
| State | **Zustand** | Simple, fast, no boilerplate (replaces Redux) |
| Graph viz | **@xyflow/react** (React Flow) | Interactive node-edge diagrams, drag & drop, great API |
| Code editor | **CodeMirror 6** | Custom language modes, excellent performance, extensible |
| Animations | **Framer Motion** | Smooth transitions for UI and visualization |
| Icons | **Lucide React** | Clean, consistent icon set |
| PWA | **vite-plugin-pwa** + **Workbox** | Service worker, precaching, offline support |
| Testing | **Vitest** | Fast, Vite-native, Jest-compatible |
| DSL parser | **Custom recursive descent parser** | Full control over syntax and error messages |

### Why Not...

| Alternative | Reason for rejection |
|-------------|---------------------|
| Next.js / Remix | No server needed -- pure client-side SPA/PWA |
| Redux | Overkill for this app. Zustand is simpler |
| D3.js | Lower level than React Flow, more work for interactive graphs |
| Graphviz (WASM) | Static rendering, not interactive. Can't drag nodes |
| Monaco Editor | Heavier than CodeMirror 6, harder to customize for custom DSL |
| ANTLR / PEG.js | External parser generators add complexity. Custom recursive descent gives better error messages |

---

## 13. Architecture

### Directory Structure

```
grapholux/
  public/
    icons/                    # PWA icons (various sizes)
    manifest.json             # PWA manifest
  src/
    core/
      dsl/
        lexer.ts              # Tokenizer
        parser.ts             # Recursive descent parser
        ast.ts                # AST node types
        typechecker.ts        # Type checking pass
        interpreter.ts        # Runtime interpreter
        builtins.ts           # Built-in types and methods
        errors.ts             # Error types with source locations
      engine/
        frame.ts              # Frame data structure
        timeline.ts           # Timeline management
        proxy.ts              # Reactive proxy for mutation tracking
        scheduler.ts          # Frame batching and granularity control
      objects/
        graph.ts              # Graph implementation
        state-machine.ts      # StateMachine implementation
        pushdown-machine.ts   # PushdownMachine implementation
        turing-machine.ts     # TuringMachine implementation
        tree.ts               # Tree / BinaryTree implementation
        matrix.ts             # Matrix implementation
        collections.ts        # List, Set, Map, Stack, Queue
      operations/
        precondition.ts       # Precondition system
        registry.ts           # Operation registry
        resolver.ts           # Precondition resolution path finder
      library/
        automata/             # Built-in automata examples (.glx files)
        graphs/               # Built-in graph examples
        sorting/              # Built-in sorting examples
        trees/                # Built-in tree examples
    ui/
      components/
        button.tsx            # shadcn/ui components
        dialog.tsx
        dropdown.tsx
        input.tsx
        slider.tsx
        tabs.tsx
        tooltip.tsx
        ...
      layout/
        app-layout.tsx        # Main app layout (three panels)
        sidebar.tsx           # Left sidebar
        split-pane.tsx        # Resizable split pane
      editor/
        code-editor.tsx       # CodeMirror wrapper
        dsl-language.ts       # CodeMirror language mode for DSL
        completions.ts        # Auto-completion provider
        error-markers.ts      # Inline error display
        line-highlight.ts     # Active line highlight during simulation
      visualization/
        viz-panel.tsx         # Main visualization container
        graph-renderer.tsx    # React Flow graph renderer
        tape-renderer.tsx     # Tape/string renderer
        list-renderer.tsx     # List/array renderer
        tree-renderer.tsx     # Tree renderer
        matrix-renderer.tsx   # Matrix/grid renderer
        set-renderer.tsx      # Set bubble renderer
        queue-renderer.tsx    # Queue/stack renderer
        multi-panel.tsx       # Multi-panel layout manager
        auto-binder.ts        # Automatic visual binding logic
        color-scheme.ts       # Semantic color assignment
      timeline/
        timeline.tsx          # Timeline controls component
        frame-label.tsx       # Frame description display
        speed-control.tsx     # Playback speed selector
      operations/
        operations-panel.tsx  # Available operations list
        precondition-badge.tsx # Green/red precondition indicator
        resolution-path.tsx   # Suggested operation sequence
        param-input.tsx       # Parameter input for operations
      properties/
        properties-panel.tsx  # Object properties display
      library/
        library-browser.tsx   # Example library browser
        example-card.tsx      # Single example preview card
    store/
      app-store.ts            # Zustand store (project state, UI state)
      project-store.ts        # Project persistence (IndexedDB)
    utils/
      cn.ts                   # Tailwind class merge utility
      debounce.ts
      base64.ts               # URL encoding for sharing
    App.tsx                   # Root component
    main.tsx                  # Entry point
    index.css                 # Global styles + Tailwind
    sw.ts                     # Service worker (Workbox)
  index.html
  vite.config.ts
  tailwind.config.ts
  tsconfig.json
  package.json
```

### Data Flow

```
User writes DSL code
        |
        v
  Code Editor (CodeMirror)
        |
        v
  Lexer -> Tokens
        |
        v
  Parser -> AST
        |
        v
  Type Checker -> Typed AST + Errors
        |
        v
  [If simulation] Interpreter runs with reactive proxies
        |                              |
        v                              v
  Mutation events              Frame timeline
        |                              |
        v                              v
  Auto-binder detects          Timeline UI controls
  visual bindings                      |
        |                              v
        v                     Frame selection
  Renderers draw current      (play/pause/step)
  frame state
        |
        v
  Visualization panel updates
```

### DSL Pipeline Details

**Lexer**: Converts source text to tokens. Handles identifiers, keywords, literals, operators, punctuation. Produces source locations for error reporting.

**Parser**: Recursive descent parser. Produces an AST (Abstract Syntax Tree). Each AST node carries its source location for error highlighting in the editor.

**Type Checker**: Walks the AST and assigns types to every expression. Catches type errors (e.g., calling `isDeterministic()` on a Graph). Also resolves which operations are available for which types.

**Interpreter**: Walks the typed AST and executes it. For simulations, it wraps visual objects in reactive proxies and emits mutation events. It also manages the frame timeline.

### Reactive Proxy System

The interpreter creates JavaScript Proxy objects around visual objects. The proxy intercepts:

- Property sets (`obj.x = value`)
- Method calls that mutate (`set.add(x)`, `list.push(x)`, `queue.dequeue()`)
- Index sets (`list[i] = value`, `matrix[i][j] = value`)

Each intercepted mutation:
1. Records the old and new state
2. Emits a mutation event
3. The scheduler collects mutations and creates frames based on the current granularity setting

---

## 14. DSL Grammar (Formal)

```
program        = statement*

statement      = letDecl | varDecl | objectDef | operationDef 
               | simulationDef | fnDef | exprStatement

letDecl        = "let" IDENT (":" type)? "=" expression
varDecl        = "var" IDENT (":" type)? "=" expression

objectDef      = "let" IDENT "=" typeName "{" objectBody "}"
objectBody     = objectField ("," objectField)*
objectField    = IDENT ":" expression

operationDef   = "operation" IDENT "(" params ")" "->" type
                 requiresClause*
                 block

simulationDef  = "simulation" IDENT "(" params ")" ("->" type)?
                 requiresClause*
                 block

fnDef          = "fn" IDENT "(" params ")" "->" type block

requiresClause = "requires" expression "::" STRING

params         = param ("," param)*
param          = IDENT ":" type

type           = typeName ("<" type ("," type)* ">")?
typeName       = "Number" | "String" | "Boolean"
               | "List" | "Set" | "Map" | "Stack" | "Queue"
               | "Graph" | "DirectedGraph" | "WeightedGraph"
               | "StateMachine" | "PushdownMachine" | "TuringMachine"
               | "Tree" | "BinaryTree" | "Matrix"
               | "Node" | "Edge" | "TreeNode"

block          = "{" statement* "}"

expression     = assignment | ternary

assignment     = (memberExpr "=")? ternary

ternary        = "if" expression "then" expression "else" expression
               | logicalOr

logicalOr      = logicalAnd ("or" logicalAnd)*
logicalAnd     = equality ("and" equality)*
equality       = comparison (("==" | "!=") comparison)?
comparison     = addition (("<" | ">" | "<=" | ">=") addition)?
addition       = multiplication (("+" | "-") multiplication)*
multiplication = unary (("*" | "/" | "%") unary)*

unary          = ("not" | "-") unary | postfix

postfix        = primary (memberAccess | indexAccess | callExpr)*
memberAccess   = "." IDENT
indexAccess    = "[" expression "]"
callExpr       = "(" arguments? ")"

primary        = NUMBER | STRING | "true" | "false" | "Infinity"
               | IDENT
               | "(" expression ")"
               | listLiteral | setLiteral | mapLiteral
               | lambda

listLiteral    = "[" (expression ("," expression)*)? "]"
setLiteral     = "{" (expression ("," expression)*)? "}"
mapLiteral     = "{" (mapEntry ("," mapEntry)*)? "}"
mapEntry       = expression ":" expression

lambda         = IDENT "=>" expression
               | "(" params ")" "=>" expression

arguments      = expression ("," expression)*

// Control flow (inside blocks)
ifStatement    = "if" expression block ("else" "if" expression block)* ("else" block)?
whileStatement = "while" expression block
forStatement   = "for" IDENT "in" expression block
               | "for" IDENT "in" expression ".." expression block
returnStatement= "return" expression?
continueStatement = "continue"
breakStatement = "break"

// Object definition syntax for specific types
graphEdge      = IDENT "--" IDENT                        // undirected
               | IDENT "-->" IDENT                       // directed
               | IDENT "--(" expression ")--" IDENT      // weighted undirected
               | IDENT "--(" expression ")-->" IDENT     // weighted directed

transitionDef  = IDENT "--" expression "-->" IDENT       // state machine
               | IDENT "--eps-->" IDENT                  // epsilon transition

turingRule     = IDENT "," expression "->" "write" expression "," "move" ("L"|"R"|"S") "," "goto" IDENT

pdaRule        = IDENT "," expression "," expression "->" ("push(" expression ")" | "pop" | "nop") "," IDENT

// Tokens
IDENT          = [a-zA-Z_][a-zA-Z0-9_]*
NUMBER         = [0-9]+ ("." [0-9]+)?
STRING         = '"' [^"]* '"'
COMMENT        = "//" [^\n]* | "/*" .* "*/"
```

### File Extension

Grapholux DSL files use the `.glx` extension.

### Reserved Keywords

```
let, var, fn, operation, simulation, requires,
if, else, then, while, for, in, return, continue, break,
and, or, not, true, false, Infinity,
write, move, goto, push, pop, nop, eps
```

---

## 15. Example Walkthroughs

### Example 1: BFS on a Graph

**What the user writes:**

```
let g = Graph {
  nodes: [A, B, C, D, E, F]
  edges: [
    A -- B
    A -- C
    B -- D
    B -- E
    C -- F
    D -- F
  ]
}

simulation bfs(g: Graph, start: Node) -> List<Node>
  requires start in g.nodes :: "Start node must be in the graph"
{
  var visited = Set<Node> {}
  var queue = Queue<Node> {}
  var result = List<Node> {}

  queue.enqueue(start)

  while not queue.isEmpty() {
    let current = queue.dequeue()

    if visited.contains(current) {
      continue
    }

    visited.add(current)
    result.add(current)

    for neighbor in g.neighbors(current) {
      if not visited.contains(neighbor) {
        queue.enqueue(neighbor)
      }
    }
  }

  return result
}
```

**What the user sees:**

1. The graph renders as an interactive node-edge diagram (all nodes gray).
2. The operations panel shows `bfs` with a green checkmark (start node parameter needed).
3. User clicks `bfs`, types "A" as start node, clicks Execute.
4. Simulation mode activates. Timeline appears at the bottom.

**Frame 1:** queue=[A], visited={}, result=[]
- Node A is yellow (in queue)
- All others gray

**Frame 2:** queue=[B,C], visited={A}, result=[A]
- Node A is green (visited)
- Nodes B,C are yellow (in queue)
- Current highlight: A (blue flash, then green)

**Frame 3:** queue=[C,D,E], visited={A,B}, result=[A,B]
- Nodes A,B green
- Nodes C,D,E yellow
- Edge A--B highlighted

**...and so on until all nodes are visited.**

The code editor highlights the currently executing line. The timeline shows labels like "Dequeue A, visit A, enqueue B and C".

### Example 2: State Machine Minimization Pipeline

**What the user writes:**

```
let nfa = StateMachine {
  states: [q0, q1, q2, q3, q4]
  alphabet: [a, b]
  init: q0
  accept: [q3, q4]
  transitions: [
    q0 --eps--> q1
    q0 --eps--> q2
    q1 --a--> q3
    q2 --b--> q4
    q3 --a--> q3
    q4 --b--> q4
  ]
}
```

**What the user sees in the operations panel:**

```
Operations for: nfa (StateMachine)

  epsilonFree    [OK]   -- machine has epsilon transitions
  complete       [!!]   -- requires: no epsilon transitions
  determine      [!!]   -- requires: complete, no epsilon
  minimize       [!!]   -- requires: deterministic, complete, no epsilon
  complement     [!!]   -- requires: deterministic, complete
  simulate       [OK]   -- always available

  Suggested path to minimize:
  epsilonFree -> complete -> determine -> minimize
```

The user clicks through each operation. Each one produces a new object in the workspace. The visualization updates to show the current machine.

After `minimize`, the user has a minimal DFA. They can click `simulate`, enter an input string, and watch the machine process it step by step.

### Example 3: Dijkstra's Shortest Path

**What the user writes:**

```
let city = WeightedGraph {
  nodes: [Home, School, Park, Mall, Library, Cafe]
  edges: [
    Home --(4)--> School
    Home --(2)--> Park
    School --(5)--> Mall
    Park --(1)--> Mall
    Park --(8)--> Library
    Mall --(3)--> Library
    Mall --(2)--> Cafe
    Library --(1)--> Cafe
  ]
}

simulation dijkstra(g: WeightedGraph, source: Node) -> Map<Node, Number>
  requires g.isWeighted()              :: "Graph must have weights"
  requires g.allWeightsNonNegative()   :: "All weights must be >= 0"
  requires source in g.nodes           :: "Source must be in the graph"
{
  var dist = Map<Node, Number> {}
  var prev = Map<Node, Node> {}
  var visited = Set<Node> {}

  for node in g.nodes {
    dist[node] = Infinity
  }
  dist[source] = 0

  while visited.size < g.nodes.size {
    let u = g.nodes
      .filter(n => not visited.contains(n))
      .minBy(n => dist[n])

    visited.add(u)

    for (v, w) in g.weightedNeighbors(u) {
      if dist[u] + w < dist[v] {
        dist[v] = dist[u] + w
        prev[v] = u
      }
    }
  }

  return dist
}
```

**What the user sees during simulation:**

- Graph nodes show their current distance as labels: "Home: 0", "School: Inf", ...
- Visited nodes turn green
- Current node (u) is highlighted blue
- When a distance is updated, the edge flashes and the label animates from old value to new
- The `dist` map is also shown as a table below the graph
- The `visited` set appears as green-highlighted nodes on the graph

### Example 4: Sorting a List

```
let numbers = [64, 34, 25, 12, 22, 11, 90]

simulation bubbleSort(list: List<Number>) -> List<Number> {
  var arr = list.clone()
  let n = arr.size

  for i in 0..n {
    for j in 0..(n - i - 1) {
      if arr[j] > arr[j + 1] {
        let temp = arr[j]
        arr[j] = arr[j + 1]
        arr[j + 1] = temp
      }
    }
  }

  return arr
}
```

**What the user sees:**

- An array of cells: [64, 34, 25, 12, 22, 11, 90]
- Each frame: two elements being compared are highlighted yellow
- If swapped: swap animation (elements slide past each other)
- Sorted portion (right side) gradually turns green
- Current comparison pair highlighted

### Example 5: Turing Machine

```
let binary_increment = TuringMachine {
  states: [scan, carry, done]
  alphabet: [0, 1, _]
  init: scan
  accept: [done]
  blank: _
  transitions: [
    scan, 0 -> write 0, move R, goto scan
    scan, 1 -> write 1, move R, goto scan
    scan, _ -> write _, move L, goto carry
    carry, 0 -> write 1, move L, goto done
    carry, 1 -> write 0, move L, goto carry
    carry, _ -> write 1, move R, goto done
  ]
}

simulation run(m: TuringMachine, input: String) -> String {
  m.tape = input.chars()
  m.head = 0
  m.state = m.init

  while m.state not in m.accept {
    let char = m.tape[m.head]
    let rule = m.delta(m.state, char)

    m.tape[m.head] = rule.write
    m.state = rule.nextState

    if rule.move == R {
      m.head = m.head + 1
      if m.head >= m.tape.size {
        m.tape.add(m.blank)
      }
    } else if rule.move == L {
      m.head = m.head - 1
    }
  }

  return m.tape.join("")
}
```

**What the user sees:**

- **Top panel**: State diagram -- current state highlighted, last-used transition emphasized
- **Bottom panel**: Tape -- horizontal cells, head position marked with an arrow
- Each frame: head moves, cell value changes, state transitions
- After completion: accepted/rejected indicator

---

## Open Questions

These are design decisions that need further exploration:

1. **Custom type definitions.** Should users be able to define entirely new types? e.g., `type Point { x: Number, y: Number }`. This adds power but complexity to the type checker and visualization system.

2. **Custom renderers.** Should users be able to define how their custom types are rendered? Or should we stick to built-in renderers only?

3. **Multi-file projects.** How do files reference each other? Import statements? Automatic merging?

4. **Error recovery in the parser.** How much effort to spend on continuing after parse errors to show multiple errors at once?

5. **Performance limits.** What happens when a simulation generates 10,000+ frames? Lazy generation? Virtual scrolling in timeline?

6. **Collaborative editing.** Future feature: real-time collaboration via CRDTs? Or too complex for v1?

7. **Plugin system.** Should third parties be able to add new types and renderers? This would make the platform truly extensible.

8. **Educational mode.** Special mode for teachers: lock the algorithm, let students only change the input and observe. Step-by-step quizzes ("what is the next state?").

---

## Summary

Grapholux is an **algorithmic sandbox** that combines:

- A **simple, readable DSL** for defining data structures and algorithms
- **Automatic visualization** that tracks every mutation without annotations
- A **precondition system** that guides users through operation dependencies
- A **beautiful, modern UI** with interactive visualizations
- **Offline-first PWA** that works anywhere

The core insight is that visualization should be a runtime feature, not a language feature. The user writes clean algorithm code. The system handles the rest.
