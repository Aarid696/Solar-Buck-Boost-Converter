# Mileage Incrementation of Electric Vehicle

## Project Overview

This project investigates the use of rooftop solar power to improve electric vehicle driving range. The proposed approach uses solar energy to support auxiliary and control loads, reducing demand on the main traction battery and preserving more battery energy for propulsion.

The main objective is to slow the reduction in battery state of charge so that the vehicle can operate longer between charges.

## Proposed System

The design considers four 120 watt photovoltaic panels connected in parallel, providing a nominal capacity of 480 watts within an estimated rooftop area of 2.8 square metres.

A DC to DC converter is designed to charge a 15 volt battery from the photovoltaic array. The solar powered subsystem is intended to support vehicle auxiliary loads while the main battery supplies the traction motor.

## Methodology

MATLAB and Simulink are used to model battery discharge and power electronic circuits.

Battery state of charge reduction is compared under two operating conditions:

1. The main battery supplies both the motor and auxiliary loads.
2. The main battery supplies only the motor.

The report also examines solar irradiance, panel configurations, converter parameters, motor selection, battery technologies, efficiency, costs, and implementation challenges.

## Main Takeaway

**Solar power can help reduce auxiliary demand on the main battery, slowing its state of charge depletion.** This preserves more energy for driving and offers a potential increase in mileage per charge.

The project evaluates this approach through modelling and simulation. Actual driving range improvement requires hardware implementation and vehicle testing.

## Future Scope

Further work includes:

- Developing a hardware prototype.
- Testing under different sunlight conditions.
- Improving charging control.
- Measuring the complete system energy balance.
- Measuring actual driving range improvement.

## Academic Details

- **Department:** Electrical Engineering
- **Institution:** National Institute of Technology Raipur
- **Supervisor:** Dr Swapnajit Pattnaik
- **Contributors:** Akash Patel, Paila Likhitha, Himanshu Agrawal, Rama Kant Yadav, Monish Dongre
