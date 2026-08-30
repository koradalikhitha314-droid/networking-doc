## Day 4 – Cisco IOS and CLI

# 1. Introduction to Cisco IOS

Cisco devices such as routers and switches run an operating system called Cisco IOS (Internetwork Operating System).

Cisco IOS is responsible for providing the features and commands needed to configure, manage, and troubleshoot Cisco networking devices.

Unlike a normal computer where we commonly interact with the operating system through a GUI, Cisco devices are commonly managed through a CLI (Command-Line Interface).

The CLI allows us to communicate with the Cisco IOS by entering commands.

# 2. Accessing the Cisco CLI

When we connect to a Cisco router or switch through the CLI, we enter different command modes.

Each mode provides different levels of access and different commands.

The main modes I learned are:
User EXEC mode
Privileged EXEC mode
Global Configuration mode

# 3. User EXEC Mode

When we initially access a Cisco device, we are placed in User EXEC mode.

The prompt looks like:R1>

The > symbol indicates that we are in User EXEC mode.

This mode provides only basic access to the device.

We can perform some basic monitoring and information-gathering commands, but we cannot make configuration changes.

Example:R1>

To move from User EXEC mode to Privileged EXEC mode, we use:

R1> enable

After entering enable, the prompt changes to:R1#

# 4. Privileged EXEC Mode

The prompt:R1#

indicates Privileged EXEC mode.

This mode provides more access than User EXEC mode.

From this mode, we can:

View more detailed information
Perform troubleshooting
Test network connectivity
View configuration information
Access configuration modes

However, we still cannot directly make configuration changes to the device.

Example
R1# show ip interface brief

This command can be used to view information about the router's interfaces.

# 5. Global Configuration Mode

To make actual configuration changes, we enter Global Configuration mode.

From Privileged EXEC mode, we use:

R1# configure terminal

The prompt changes to:

R1(config)#

The (config) indicates that we are now in Global Configuration mode.

In this mode, we can make configuration changes to the device.

For example:

R1(config)# hostname Router1

This changes the hostname of the router.

# 6. Moving Between Modes

The exit command moves us one level back.

For example:

R1(config)# exit
R1#

We moved from Global Configuration mode back to Privileged EXEC mode.

Similarly:

R1# exit
R1>

moves from Privileged EXEC mode back to User EXEC mode.

Another useful command is:

R1(config)# end

The end command takes us directly back to Privileged EXEC mode.

We can also use:

Ctrl + Z

to return directly to Privileged EXEC mode from a configuration mode.

# 7. Getting Help Using ?

Cisco IOS provides a very useful built-in help system.

We can type:

?

to display the commands available in the current mode.

For example:

R1# ?

will show the commands available in Privileged EXEC mode.

Context-sensitive help

We can also use ? after a command or partial command.

For example:

R1# show ?

This displays the options available after the show command.

We can also type:

R1# show ip ?

to see the commands available after show ip.

This is called context-sensitive help.

# 8. Using the TAB Key

Cisco IOS also supports command completion using the TAB key.

Instead of typing the complete command:

configure

we can type:

conf

and press TAB.

If the abbreviation uniquely identifies a command, IOS automatically completes it.

This saves time and reduces typing.

# 9. Command Abbreviations

Cisco IOS allows us to use shortened versions of commands as long as the abbreviation is unique in the current context.

For example:

R1> en

can be interpreted as:

enable

because en uniquely identifies the enable command in that context.

If the abbreviation is not unique, we need to type more characters.

The ? command can help us determine the available commands.

Important point

The abbreviation does not have to be a fixed number of characters. It only needs to be unambiguous.

# 10. Running Configuration

Cisco IOS maintains a configuration called the running configuration.

The running configuration contains the configuration that is currently active and being used by the device.

We can view it using:

R1# show running-config

or:

R1# show run

Any configuration changes we make are initially made to the running configuration.

However, the running configuration is stored in RAM, so it is lost if the device is restarted unless we save it to the startup configuration.

# 11. Startup Configuration

The startup configuration is the configuration that the device loads when it starts up.

It is stored in NVRAM.

We can view it using:

R1# show startup-config

The important difference is:

Configuration	Stored in	Purpose
Running-config	RAM	Currently active configuration
Startup-config	NVRAM	Configuration loaded after reboot

# 12. Saving the Configuration

After making changes, we need to save the running configuration to the startup configuration.

The commonly used command is:

R1# copy running-config startup-config

The shorter form is:

R1# copy run start

Another older command that may also be seen is:

R1# write memory

or simply:

R1# write

# 13. Configuring Passwords

Cisco devices can be configured with passwords to control access to different modes.

For example, we can configure a password for entering Privileged EXEC mode.

A commonly used method is:

R1(config)# enable secret cisco

This configures the privileged EXEC password.

Later, when we enter:

R1> enable

the router asks for the configured password.

enable secret vs enable password

Cisco provides both:

enable password

and:

enable secret

enable secret is preferred because it stores the password using a stronger one-way hash mechanism.

Therefore, in modern Cisco configurations, we generally use:

R1(config)# enable secret cisco

rather than:

R1(config)# enable password cisco

# 14. Password Encryption

There is an important distinction here.

If we configure certain plain-text passwords, they may appear in the configuration when we use:

R1# show running-config

To obfuscate plain-text passwords in the configuration, we can use:

R1(config)# service password-encryption

After enabling this, applicable plain-text passwords are encrypted/obfuscated in the displayed configuration.

However, service password-encryption is not a replacement for enable secret.

For privileged EXEC access, enable secret is the preferred method.