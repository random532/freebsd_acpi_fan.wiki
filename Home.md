
# Generic acpi fan device "skeleton" driver.
This is a work in progress!
What it currently does:
- driver attaches to the fan
- it checks for acpi version 0 and acpi version 4.

The actual acpi 4 fan control needs to be programmed still.
I prefer sysctls, but an alternative would be control via /dev/acpi.

I have no fan device for testing. Once I find one, I will finish this project.
I never compiled the code. It will have bugs at this stage.



