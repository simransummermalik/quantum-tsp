Copying from the Notebook:
Goal
We will solve a tiny Traveling Salesperson Problem for our own campus picks
We will compare a trusted classical answer with a quantum flavored answer using QAOA
You control the campus buildings and the distance matrix

What the distance matrix is
D i j means the cost to go from i to j
Units can be minutes or meters or any one unit that is consistent everywhere
Diagonal is zero because staying in the same place costs nothing
If walking is pretty symmetric then D i j equals D j i

What the classical solver does
OR Tools finds the best tour that visits each building exactly once and returns to the start
This is our reality check

What the quantum part does
We translate the same cost function into a quadratic program
That maps to a Hamiltonian that a QAOA circuit can feel
QAOA starts in a state that represents many possible tours
Then it applies the cost unitary and a mixer unitary in layers
A tiny optimizer tunes the angles
We measure and decode a tour and score it with our own matrix

What you change
Only the buildings list and the D matrix in the next cell
Everything else adapts
