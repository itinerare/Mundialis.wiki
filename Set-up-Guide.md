THIS GUIDE IS WIP.

# Requirements

Before performing setup, you should familiarize yourself with Mundialis' requirements as well as the tools you will need for setup.

For a web host, you will require:

- PHP 7.4
- MySQL (or equivalent)
- SSH Access

Note that you need PHP 7.4 **specifically**; an earlier or later version has no guarantee of working.

If you run Mundialis on your own machine/locally, you will not need SSH access. You will, however, still need the rest of the requirements. You will also not be able to access your site except via your local network (Wi-Fi, etc.)

## Software

For either local or web hosting, you will need:
- A git client. Sourcetree is recommended for those new to git, but which one you use does not matter so long as you use one. **You must use git or no support will be provided regarding updates, etc.**
- A text editor (Visual Studio Code is recommended)
- A command line programm (for your computer. On windows, this is Command Prompt or Powershell)

If installing on a web host:

- PuTTY (if using Windows): this allows you to SSH into your web server
- An FTP client. On Windows, WinSCP is recommended (it can import settings from PuTTY as well)

# Setup

## Preface

There are three main steps to setting up your own Mundialis site. These are:

1. Obtaining and setting up the files and server (for web hosting)
2. Setting up the database and basic site settings and information
3. Configuring the site
