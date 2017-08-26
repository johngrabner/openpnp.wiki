# Modifications of OpenPnP
# 2 Pump Systems

Current OpenPnP implements a one Pump System. Meaning, PUMP_ON_COMMAND and PUMP_OFF_COMMAND can only be placed on default and not on a specific Nozzle.  So regardless of what nozzle is picking up a component, both pumps must be turned on.

Changing the enum CommandType from ".... PUMP_ON_COMMAND" to ".... PUMP_ON_COMMAND(true)" would allow each nozzle to control an independent pump.

# Reference Drag Feeder With Pin Sensor And Strip Stepper

This feeder does everything the ReferenceDragFeeder does with the additional optional capability of detecting stuck drag pins and automating the peeling of component tape.  If this gets incorporated into OpenPnP, then I suggest this functionality be added to the ReferenceDragFeeder rather than adding this superset drag feeder.  

## Drag Feeder Component Overview

## Drag Feeder Commands

## Drag Feeder Sequence

## Drag Feeder Example Controller Config


