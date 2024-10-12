**Date of meeting**: 2.10.2024

**Participants**: Vladimir Vaculík, Adam Forgáč, Lukáš Mihál, Lucia Benovicsová, Michal Vančo

## Planned agenda:
- Tour of the premises
- Description of the current situation
- Description of how printers control works
- Description of how the door opens
- Used programming languages
- Plan for the future (requirements)
- Side info

### Tour of the premises
- the object consists of two parts - a workshop and a café
- for both parts there is at least one requirement to be fulfilled

### Description of the current situation
- a prototype system is created
- everything is controlled by a membership card
- access to the workshop is controlled by a membership card and a module on the door
- to use the 3D printer, a membership card is required
- each member can show their card in the café for a discount

### Description of how printers control works
- there is a central computer running a script that controls the operation of the printers
- there is an online network through which the printers are connected via a module at the printer
- once printing has started, there is a limit of 5 min to attach the membership card to the module
- if the card is not attached, printing stops

### Description of how the door opens
- a membership card is attached to the module on the door
- the module sends an endpoint request (with the card number) to the central server
- the server checks the access rights from the card using the database
- the request takes approximately 3 to 4s on a poor connection
- after the response, the module signals access (allowed, denied and error) with 3 LED lights

### Used programming languages
- the current system uses Python in the modules and PHP on the backend
- the printer module works with the Octopy version
- permissions and member data are stored in the database

### Plan for the future (requirements)
- the current codes need to be optimised and modified
- the existing scripts lack more complex logic and need to be implemented
- the door opening process needs to be extremely optimised and the checking time needs to be reduced
- in the café it would be useful to create an automatic check of the discount card, e.g. by a module for attaching

### Side info
- we will be sent a GitHub repository with the current state of the system and hardware
- we can use the internal chat "Slab" for communication
- the interface for booking machine time will not be addressed yet
