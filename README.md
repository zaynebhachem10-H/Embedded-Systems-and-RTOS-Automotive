# Embedded Systems and Real-Time Operating Systems — Automotive Perspective

## Overview

This repository documents practical work and technical learning in Embedded C, STM32 microcontrollers, and Real-Time Operating Systems (RTOS), with a focus on concepts relevant to automotive embedded software engineering.

The work is based on practical laboratory exercises using an STM32F407 microcontroller and CMSIS-RTOS V2 / FreeRTOS.

Rather than focusing only on code implementation, this repository explores how embedded software concepts can be applied to real-time systems, particularly Electronic Control Units (ECUs).

## Technical Environment

- **Microcontroller:** STM32F407 (ARM Cortex-M4)
- **Programming language:** Embedded C
- **RTOS:** FreeRTOS
- **RTOS API:** CMSIS-RTOS V2
- **Development environment:** STM32CubeIDE / STM32CubeMX
- **Hardware peripherals:** GPIO, EXTI, USART, timers
- **Debugging and analysis:** Serial communication, debugging tools and execution observation

## Laboratory Work

| Lab | Main topics |
|---|---|
| 01 | Embedded C fundamentals and memory concepts |
| 02 | STM32 Bare-Metal programming and peripheral registers |
| 03 | RTOS task creation, management and scheduling |
| 04 | Inter-task communication using queues and mailboxes |
| 05 | Synchronization using semaphores and mutexes |
| 06 | Interrupt management and shared-resource protection |

Each laboratory includes implementation examples, source code, technical explanations, observations and lessons learned.

## Automotive Engineering Perspective

The practical exercises provide a foundation for understanding concepts encountered in automotive ECUs.

Examples of these connections include:

- **Task scheduling:** Periodic and event-driven software activities in an ECU.
- **Task priorities:** Managing tasks with different timing and functional requirements.
- **Queues:** Exchanging messages and data between independent software tasks.
- **Semaphores:** Synchronizing events, including hardware interrupt notifications.
- **Mutexes:** Protecting shared resources and understanding priority inversion.
- **Interrupts:** Responding to hardware events while keeping interrupt handlers short.
- **Real-time constraints:** Understanding execution time, deadlines, task periods and predictable behavior.

These connections are discussed as engineering applications of the laboratory concepts, not as claims that the STM32 exercises constitute a production automotive ECU.

## Engineering Lessons and Observations

Beyond successful implementation, this repository documents practical challenges encountered during development:

- Understanding the difference between Bare-Metal execution and RTOS-based execution.
- Observing task states and scheduling behavior.
- Analyzing asynchronous communication between tasks.
- Understanding blocking, timeouts and synchronization.
- Identifying race conditions and shared-resource conflicts.
- Understanding why interrupt handlers should remain short.
- Exploring the importance of predictable timing in real-time embedded applications.

## Project Scope

This is an educational and technical learning portfolio. The implementations are experimental STM32 exercises intended to develop embedded software engineering skills.

They are not certified automotive software and do not claim compliance with ISO 26262 or AUTOSAR specifications.

## Objective

The objective is to build a strong foundation in real-time embedded software development and progressively connect microcontroller-level implementation concepts to automotive software architectures and ECU engineering.
