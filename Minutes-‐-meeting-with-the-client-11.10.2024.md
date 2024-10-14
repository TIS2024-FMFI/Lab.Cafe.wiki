Date of meeting: 11.10.2024

Participants: Vladimir Vaculík, Adam Forgáč, Lukáš Mihál, Lucia Benovicsová, Michal Vančo

Planned agenda:

* specify the requirements

## Current status
Description: system for managing machines, memberships, and members at Lab.cafe
### Used systems:
Woocommerce, Make.com, Superfaktura, Airtable, Octoprint
Fabman: This serves as the main database of our members and manages machine access.

Internal system Otello:
This system is used to manage simple data models. Used to manage the list of printers and issue orders.
Built on CodeIgniter, PHP, MySQL

## Functionality:
### Membership purchase
People pay for membership via Woocommerce/Wordpress at [www.Lab.cafe](http://www.lab.cafe/). We use the Woocommerce Subscriptions module, which bills the user on a monthly basis.

### Integrations
Membership information is synchronized with Fabman.io via make.com.

### Machine access
Fabman Bridge is used for machine access. Based on the RFID card, it verifies in Fabman if the user is trained to use the machine. If so, the Fabman Bridge turns on the machine.

### Access to premises / locks
custom hardware reads the membership card and, if access is allowed, unlocks the door for a few seconds. The lock calls our API on the Otello system, where further processes can be handled.

### POS terminal
Used to record members' consumption based on their card.
It's custom hardware that reads the member’s card and stores the currently valid name on the server. This is then displayed via PapayaPOS during payment. After the transaction in PapayaPOS, the account is saved in Airtable.
Process: The member goes to the bar to pay for their consumption. They place their card on the LabPOS terminal. It verifies on the server who the member is and displays their name on the screen. The bartender selects payment via the hotel system in PapayaPOS. Consequently, PapayaPOS calls a predefined endpoint in Otello, which returns the result.

### Print farm
Used to control and manage the rights for printing on 3D printers.
Each 3D printer has its own Raspberry Zero 2W running Octoprint, which is used to monitor the printer’s status and the current print job.
A central server (running on a Raspberry Pi) functions as a control unit. It displays a list of 3D printers and their current status. If a printer starts a new print job, the user must "Claim" the print within 5 minutes. Otherwise, the print is stopped. Each print job is logged to the server, along with the user it belongs to. At the end of the month, the usage for each user is calculated. The list and configuration of printers are managed through the internal Otello system.

### API endpoints:

Button Access (configures when someone can enter the space via the button based on time)
Door access (configures whether the person has access to a specific lock ID). It checks if the member is active in Fabman and what type of membership they have (hobby member only on Wednesday, maker member every day)
LabPOS - one call returns the name of the current member whose card is scanned. Another call saves the sent block to Airtable.
LabPOS_active member - sets the name of the current member (possibly into a file)