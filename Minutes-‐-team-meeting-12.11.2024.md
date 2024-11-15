**Date of meeting**: 12.11.2024

**Participants**: Adam Forgáč, Lukáš Mihál, Lucia Benovicsová, Michal Vančo

# Agenda
- meeting with the client to approve implementation process
- suggest solutions for 3d printers
- continue in writing the software design document
- new issues

# Suggest solutions for 3d printers
We found that we need to answer additional questions. We have sent these questions to the client and are awaiting a response.

# Meeting with the client to approve implementation process

## Door Lock
upon the first card attachment, the module remembers the member, and after the card expires, it will remove them.

## POS Terminál
terminal remembers used cards, when new card is attached it ask central server and verify it, similar to doorlock, after expiration, saved data can be deleted.

## 3D printers
the main server gradually asks each printer what its state is, it must answer. It then stores and displays the necessary data in the form for each.


# Planned agenda
- Start drawing UML diagrams
- finalize software design document