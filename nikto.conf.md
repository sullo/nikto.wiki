**Configuration File**

In most situations the default configuration file will work without modification. Sometimes, tuning may be required, or some things may need to be changes.

Nikto will look for a configuration file with precedence to a local (same directory as Nikto), then in user's home directory, and finally in `/etc/`.

**Modifying**

To make changes to the config, rename `nikto.conf.default` to `nikto.conf` before editing to prevent conflicts with updates.

**Format**

The configuration files are formated like a standard Unix configuration file: blank lines are ignored, any line starting with a # is ignored, variables are set with VariableName=Value line.

**Variables**

See the main article [[Config Variables]] for all configuration variables.

For live database reporting (`-Format sqld`), also see [[SQL Direct Reporting]] for the `DB_*` settings and the `NIKTO_DB_USER` / `NIKTO_DB_PASS` environment variables.
