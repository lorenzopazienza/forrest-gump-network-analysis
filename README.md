# Case study on the Forrest Gump interaction network

Group project, Social Network Analysis (Prof. Xavier Venel), BSc in Management and Artificial Intelligence, Luiss Guido Carli University, Rome, academic year 2025/2026.

**Team:** Ruben Arena, Lavinia Bertelli, Claudio De Acutis, Lorenzo Pazienza (group leader), and Alessandro Vertunni

## Overview
This project explores the structure of the *Forrest Gump* character interaction network using techniques from Social Network Analysis (SNA).

The analysis focuses on:
- community detection,
- hub identification,
- structural heterogeneity,
- centrality analysis,
- graph visualization.

The project was developed using Python, NetworkX, and Gephi.

To run the notebook, install the requirements (`pip install -r requirements.txt`) and open `notebook/notebook.ipynb` from the `notebook/` folder.

---

## Objectives
- Analyze the topology of the network
- Detect communities and clusters
- Identify influential hubs
- Study graph connectivity
- Visualize network structures

---

## Technologies
- Python
- NetworkX
- Pandas
- NumPy
- Matplotlib
- Gephi
- Jupyter Notebook

---

## Dataset
The dataset represents interactions between characters from the movie *Forrest Gump*.

- `nodes.csv` → characters
- `edges.csv` → interactions between characters

---

## Repository Structure

```text
├── data/
│   ├── nodes.csv
│   ├── edges.csv
│   └── gprops.csv
│
├── notebook/
│   └── notebook.ipynb
│
├── figures/
│   └── Gephi_Graph.png
│
├── LICENSE
├── README.md
└── requirements.txt
```

---

## License

MIT License, see [`LICENSE`](LICENSE). The network data in `data/` is not covered by this license.
