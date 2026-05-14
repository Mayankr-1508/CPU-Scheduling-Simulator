# CPU-Scheduling-Algorithms

An implementation of various CPU scheduling algorithms in C++. The algorithms included are First Come First Serve (FCFS), Round Robin (RR), Shortest Process Next (SPN), Shortest Remaining Time (SRT), Highest Response Ratio Next (HRRN), Feedback (FB) and Aging.

## Table of Contents
- [CPU-Scheduling-Algorithms](#cpu-scheduling-algorithms)
    - [Algorithms](#algorithms)
        - [First Come First Serve (FCFS)](#first-come-first-serve-fcfs)
        - [Round Robin with varying time quantum (RR)](#round-robin-with-varying-time-quantum-rr)
        - [Shortest Process Next (SPN)](#shortest-process-next-spn)
        - [Shortest Remaining Time (SRT)](#shortest-remaining-time-srt)
        - [Highest Response Ratio Next (HRRN)](#highest-response-ratio-next-hrrn)
        - [Feedback (FB)](#feedback-fb)
        - [Feedback with varying time quantum (FBV)](#feedback-with-varying-time-quantum-fbv)
        - [Aging](#aging)
    - [Input Format](#input-format)
    - [Contributors](#contributor)

## Algorithms

### First Come First Serve (FCFS)
First Come First Served (FCFS) is a scheduling algorithm in which the process that arrives first is executed first. It is a simple and easy-to-understand algorithm, but it can lead to poor performance if there are processes with long burst times. This algorithm does not have any mechanism for prioritizing processes, so it is considered a non-preemptive algorithm.

### Round Robin with varying time quantum (RR)
Round Robin (RR) with variable quantum is a scheduling algorithm that uses a time-sharing approach to divide CPU time among processes. In this version of RR, the quantum (time slice) is not fixed and can be adjusted depending on the requirements of the processes.

### Shortest Process Next (SPN)
Shortest Process Next (SPN) is a scheduling algorithm that prioritizes the execution of processes based on their burst time. It is a non-preemptive algorithm which means that once a process starts executing, it runs until completion or until it enters a waiting state.

### Shortest Remaining Time (SRT)
Shortest Remaining Time Next (SRT) is a scheduling algorithm similar to SPN, but it is a preemptive algorithm. This means once a process starts executing, it can be interrupted by a new process with a shorter remaining time.

### Highest Response Ratio Next (HRRN)
Highest Response Ratio Next (HRRN) is a scheduling algorithm that prioritizes the execution of processes based on their response ratio. It is a non-preemptive algorithm.

### Feedback (FB)
Feedback is a scheduling algorithm that allocates CPU time to different processes based on their priority level using multiple priority queues. When a process completes its quantum, it is moved to the next lower priority queue.

### Feedback with varying time quantum (FBV)
Same as Feedback but assigns a different time quantum for each priority level, allowing the algorithm to be more efficient.

### Aging
To overcome starvation, an aging scheduler increases the priority of all the ready processes by a constant number on each rescheduling operation. This ensures each ready process eventually becomes the highest priority.

## Input Format
Refer to the project documentation for specific comma-separated formatting for algorithm selection and process details as seen in `input.txt`.

## Contributor
- Mayank Raj
