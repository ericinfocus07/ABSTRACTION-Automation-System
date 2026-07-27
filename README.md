# ABSTRACTION-Automation-System

# Overview

This project demonstrates the concept of **Abstraction** in Object-Oriented Programming using Python's `abc` module.

A Building Automation System is modeled where every system in the building must support the same operations:

- Start
- Stop
- Status

An abstract class is used to define these operations, while each child class provides its own implementation.

## Classes

### Abstract Class

- BuildingSystem

### Child Classes

- AirConditioningSystem
- LightingSystem
- SecuritySystem
- FireAlarmSystem

## OOP Concepts Demonstrated

- Abstraction
- Abstract Classes
- Abstract Methods
- Inheritance
- Polymorphism

## How It Works

The program creates objects of each building system and stores them in a list.

A single loop calls:

- `start()`
- `status()`
- `stop()`

Because each class implements these methods differently, Python demonstrates polymorphism while following the abstraction contract.

## Expected Output

```
Air Conditioning System started.
Air Conditioning System is cooling the auditorium.
Air Conditioning System stopped.
----------------------------------------

Lighting System switched on.
Lighting System is illuminating the auditorium.
Lighting System switched off.
----------------------------------------

Security System activated.
Security System is monitoring all entrances.
Security System deactivated.
----------------------------------------

Fire Alarm System activated.
Fire Alarm System is monitoring for smoke and fire.
Fire Alarm System deactivated.
----------------------------------------
```

## Author

HODO ERIC
