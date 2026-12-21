# Process Scheduling

A C program that simulates three classic CPU scheduling algorithms from an operating systems course. You enter a set of processes, and it calculates the completion, turnaround and waiting time for each one, plus the averages.

## Algorithms

| # | Algorithm | Type | Notes |
|---|---|---|---|
| 1 | First Come First Served (FCFS) | Non-preemptive | Runs processes in arrival order. Simple, but short jobs can wait behind long ones (the convoy effect). |
| 2 | Shortest Job First (SJF) | Non-preemptive | Picks the shortest burst that has arrived. Gives the lowest average waiting time, but long jobs can starve. |
| 3 | Round Robin (RR) | Preemptive | Each process gets a fixed time quantum in turn. Fair and responsive; performance depends on the quantum. |

## Build and run

```bash
gcc -o scheduler aos.c
./scheduler
```

Pick an algorithm from the menu, then enter the number of processes, their IDs, burst times and arrival times (and the time quantum for Round Robin). Results are printed and also written to `file.txt`.

## Example (FCFS)

Input: 3 processes with burst times 3, 3, 8 arriving at 0, 1, 2.

```
PID   AT   BT   TaT   WT   CT
  1    0    3     3    0    3
  5    1    3     5    2    6
  2    2    8    12    4   14
Average Turn Around Time: 6.67
Average Wait Time: 2.00
```

**Key:** AT = arrival time, BT = burst time, TaT = turnaround time (CT − AT), WT = waiting time (TaT − BT), CT = completion time.

## Author

Tazzzzzzzzzz
