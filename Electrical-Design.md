The purpose of electrical design is to give the robot the components it needs to be more than just a paperweight.

The electrical design team must consider the following:
- Power consumption and distribution
- Sensors the robot needs to do its task
- Support components for actuators (motor controllers, etc)
- What microprocessor to use
- Wire management
- Overheating

Let's break each of these things down for designing the demobot into a few questions.

# Discussion
## Power Consumption and Distribution
What are the most power-hungry parts of the robot?

What is the maximum and minimum voltages required? Current? Power?

What type of battery should you use?

## Sensors
What tasks does the robot need feedback to do? What does it not need feedback for?

What sensors can be used for each task?

Are there alternatives?

## Supporting Components
What actuators are the mechanical team putting on the robot?

Do they need any electrical components to control those actuators?

What components?

## Microprocessors
What programming language is the software team using?

Can you get away with a less feature-heavy equivalent? (Arduino Uno instead of an Arduino Mega, etc)

## Wire Management
Can we hide the wire in tubes or anything on the robot?

Are my wires going to be in the way?

Can I easily rewire part of the robot with the current wiring system? (Labels, colours, etc)

## Overheating
How hot are all my components getting?

Is that temperature higher than the max temp allowed by the component?