**Date of meeting:** 12.12.2024

**Participants:** Adam Forgáč, Michal Vančo, Vladimír Vaculík

## Agenda:

- began real-world implementation of the DoorLock system

- developed core functionalities for the DoorLock:

        - RFID card reading using RDM6300

        - LED animations (FastLED) for status indications (access granted, denied, no Wi-Fi)

        - Cache management for storing user access locally (SPIFFS)

        - Integrated backend API for validating access

- uploaded DoorLock code to GitHub repository.

- implemented a local cache with automatic removal of stale entries after seven days

- next steps

        * testing and optimization of system performance

        * prepare for next meeting to review progress and finalize additional features