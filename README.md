# KAREZ-26 — Water Distribution & Pipeline Network Simulator

**Author:** Muhammad Arham (NUST University Student)  
**Language:** C++

An interactive command-line simulation engine written in C++ (using only `<iostream>` and `<iomanip>`) that models mohalla water demand, tanker allocation, terrain flow & drainage basins with memoization, and pipe network plan counting.

## Features
- **Custom Text & Parsing Engine:** Manual string length, comparison, copying, uppercasing, tokenization, and digit validation without `<string>` or `<vector>`.
- **Mohalla Demand & Search (`PEOPLE`, `SHARE`, `TANKER`, `FIND`):** Generates mohallas, computes proportional water allocation and tanker dispatching, and searches by code with comparison counting.
- **Terrain Flow & Basin Analysis (`MAP`, `TESTMAP`):** Recursive memoized drainage basin analysis comparing call counts with and without memoization.
- **Pipe Network Planning (`PIPES`, `TESTPIPES`):** Graph adjacency matrix analysis for valid pipe routing plans.
- **Interactive CLI (`ALL`, `REPORT`, `SIGN`, `HELP`, `QUIT`):** Supports batch/interactive command execution and deterministic verification signatures.

## Build & Run
```bash
g++ -std=c++17 -O2 KAREZ_599783_x.cpp -o karez
./karez
```

Once running, type `HELP` to see all available commands or start with:
```text
ID 599783
ALL
QUIT
```

## Portfolio & Contact
- Connected to [Muhammad Arham's Portfolio](https://github.com/arham721/portfolio).
- **Email:** arhumindus9@gmail.com
