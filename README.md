# Deadlock Prevention and Recovery Toolkit

### Overview
This project is a simple **Operating Systems (OS)** simulation tool that demonstrates **deadlock detection, prevention, and recovery** using the **Banker’s Algorithm**.  
It provides a **user-friendly web interface** where users can input process and resource data, run simulations, and visualize whether the system is in a safe or unsafe state.

---

### Objectives
- Detect and prevent deadlocks in real time.
- Demonstrate safe sequence generation using Banker’s Algorithm.
- Provide clear and interactive output for better understanding.
- Help students visualize how resource allocation affects process safety.

---

### Tech Stack
| Layer | Technology |
|-------|-------------|
| **Frontend** | HTML, CSS, JavaScript |
| **Backend** | Node.js with Express |
| **Algorithm** | C++ (Banker’s Algorithm Implementation) |
| **IDE Used** | Visual Studio Code |
| **Version Control** | Git & GitHub |

---

### Project Setup (Run Locally)
Follow these steps to run the project on your system:

```bash
# 1 Clone this repository
git clone https://github.com/z-lovejeet/Deadlock-Prevention-Toolkit.git

# 2 Navigate into the project folder
cd Deadlock-Prevention-Toolkit

# 3 Install Node.js dependencies
npm install

# 4 Compile the C++ algorithm
cd algorithms
g++ banker.cpp -o banker
cd ..

# 5 Start the Node.js server
node server.js
```

Then open **http://localhost:3000** in your browser.

You can also start the server with `npm start`. To use a different port, set the `PORT` environment variable, for example `PORT=4000 npm start`.

---

### How to Use
1. Enter the number of **processes** and **resources**, then click **Generate Matrices**.
2. Fill in the **Allocation** matrix (what each process holds now) and the **Max** matrix (the most each process may ever need).
3. Fill in the **Available** row (free instances of each resource).
4. Click **▶ Run Detection**.

The output box shows whether the system is in a safe state. If it is, you also get the safe sequence, and the processes in it are highlighted one by one on the Resource Allocation Graph. If it is not, the toolkit lists recovery suggestions.

---

### Example
A classic 5-process, 3-resource case:

| Process | Allocation (R0 R1 R2) | Max (R0 R1 R2) |
|---------|-----------------------|----------------|
| P0 | 0 1 0 | 7 5 3 |
| P1 | 2 0 0 | 3 2 2 |
| P2 | 3 0 2 | 9 0 2 |
| P3 | 2 1 1 | 2 2 2 |
| P4 | 0 0 2 | 4 3 3 |

Available: `3 3 2`

Output:
```
System is in a Safe State.
Safe Sequence: P1 -> P3 -> P4 -> P0 -> P2
```

---

### How It Works
The C++ program in `algorithms/banker.cpp` runs the safety check of the Banker's Algorithm:

1. It computes **Need = Max − Allocation** for every process.
2. It looks for an unfinished process whose Need fits within the currently Available resources.
3. When it finds one, it assumes that process finishes, adds the process's Allocation back to Available, and records it in the safe sequence.
4. It repeats until every process has finished (safe state) or no remaining process can run (unsafe state).

The Node.js server passes your input to this program and returns its output to the web page.

---

### API
The web page talks to one endpoint, which you can also call directly.

**`POST /detect`**

Request body (JSON): `p` (number of processes), `r` (number of resources), `alloc` and `max` (`p × r` matrices) and `avail` (array of length `r`).

```bash
curl -X POST http://localhost:3000/detect \
  -H "Content-Type: application/json" \
  -d '{"p":5,"r":3,"alloc":[[0,1,0],[2,0,0],[3,0,2],[2,1,1],[0,0,2]],"max":[[7,5,3],[3,2,2],[9,0,2],[2,2,2],[4,3,3]],"avail":[3,3,2]}'
```

Response:
```json
{"result":"System is in a Safe State.\nSafe Sequence: P1 -> P3 -> P4 -> P0 -> P2"}
```

---

### Project Structure
```
Deadlock-Prevention-Toolkit/
├── algorithms/
│   ├── banker.cpp      # Banker's Algorithm safety check (C++)
│   └── banker.exe      # Prebuilt Windows binary
├── public/
│   ├── index.html      # Web interface
│   ├── script.js       # Matrix inputs, API call and graph drawing
│   └── style.css       # Styles
├── server.js           # Express server and POST /detect endpoint
├── package.json
└── README.md
```
