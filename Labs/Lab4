## Day 4 Lab – Cisco IOS Password Configuration

![alt text](Cli.png)

In this lab, I practiced basic Cisco IOS configuration and learned how passwords are configured, displayed, protected, and saved on a router and switch.

# 1. Entering Configuration Modes

Initially, I was in User EXEC mode:R1>

I used:enable

to enter Privileged EXEC mode:

R1#

Then I used:

configure terminal

to enter Global Configuration mode:

R1(config)#

I performed this on both the router and switch.

# 2. Configuring an Enable Password

From Global Configuration mode, I configured an enable password using:

enable password CCNA

This password is required when moving from User EXEC mode to Privileged EXEC mode.

After configuring it, I used exit to return to Privileged EXEC mode and then exited again to User EXEC mode.

R1>

I then used:

enable

and tested whether the password was being requested.

In a real network, Privileged EXEC mode provides access to important administrative and troubleshooting commands. A password helps prevent unauthorized users from gaining administrative access to a router or switch.

# 3. Checking the Password in Running Configuration

After entering Privileged EXEC mode, I used:

show running-config

to view the current configuration.

I specifically checked how the password appeared in the configuration.

Initially, the enable password could appear as plain text:

enable password CCNA

This shows why storing passwords directly in the configuration is a security concern.

A network administrator may need to inspect the running configuration while troubleshooting or managing a device. If passwords are visible as plain text, anyone who can view the configuration may be able to obtain them.

# 4. Encrypting the Password

To prevent the applicable plain-text password from appearing directly in the configuration, I used:

service password-encryption

Then I checked the running configuration again:

show running-config

The enable password was now displayed in an obfuscated Type 7 format.

# Note: Type 7 is only weak obfuscation and should not be considered strong encryption.

This prevents passwords from being immediately readable when someone views a device's configuration. However, modern networks should use stronger authentication and password-protection mechanisms rather than relying on Type 7 alone.

# 5. Configuring enable secret

To use a stronger method for protecting privileged EXEC access, I configured:

enable secret Cisco

Now the device has both an enable password and an enable secret.

When both are configured, enable secret takes precedence when entering Privileged EXEC mode.

I again returned to User EXEC mode and tested:

enable

to verify which password the device accepted.

In real networks, enable secret is preferred over the legacy enable password because it uses a password-hashing mechanism instead of the weaker Type 7 obfuscation used by service password-encryption.

# 6. Saving the Configuration

Finally, I saved the current running configuration using:

write

or:

write memory

This saves:

Running-config → Startup-config

The startup configuration is stored so that the device can restore the configuration after a reboot.

Imagine a network administrator configures a router for several hours and then the router unexpectedly restarts. If the changes were not saved, they could be lost.

Therefore, after making important configuration changes, administrators save the running configuration to the startup configuration.

![alt text](Lab4.1.png)