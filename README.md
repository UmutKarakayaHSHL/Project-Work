# Project-Work

# Design and Implementation of a Deadline-Aware Baggage Sorting Controller Using FreeRTOS

## 1. What is the Problem?

Airport baggage handling systems must process baggage for multiple flights with different loading deadlines. However, the available sorting and conveyor capacity is limited. During busy periods, baggage queues can increase, creating a risk that some bags will not be processed before their required deadlines.

## 2. Why is This a Problem?

This is a problem because baggage arrival times are unpredictable, while each flight has a limited time window for baggage processing. When several flights share the same sorting resources, congestion and inefficient scheduling decisions may cause delays. Therefore, the system needs a scheduling mechanism that considers the urgency of each flight.

## 3. Motivation

The main motivation of this project is to investigate how deadline-aware scheduling can support more efficient baggage processing.

By prioritizing baggage according to flight loading deadlines, the system aims to reduce missed deadlines and improve the handling of urgent baggage, especially during high-traffic periods.

Another motivation is to demonstrate how real-time task management and automated decision-making can be implemented and evaluated in a software-only environment using FreeRTOS.

## 4. My Method

My method is to design and implement a simplified baggage handling system using C/C++ and FreeRTOS.

The system will use virtual sensors and queues to simulate baggage arrivals, processing, and sorting.

I will implement a deadline-aware scheduling algorithm that determines which available bag should be processed next based on its flight's loading deadline.

Finally, I will evaluate the system under different traffic scenarios using performance metrics such as deadline miss rate, maximum waiting time, and throughput.

## 5. Research Question

How can a deadline-aware baggage sorting controller be designed and evaluated using FreeRTOS under different simulated traffic conditions?

## 6. Project Overview

**Design and Implementation of a Deadline-Aware Baggage Sorting Controller Using FreeRTOS**

**Problem:** Limited sorting capacity and different flight deadlines.

**Method:** FreeRTOS-based software simulation with virtual sensors, queues and automated sorting tasks.

**Contribution:** Integration and evaluation of deadline-aware scheduling within a simplified embedded-control architecture.

**Evaluation:** Deadline miss rate, average and maximum waiting time, throughput, and system behavior under varying traffic loads.
