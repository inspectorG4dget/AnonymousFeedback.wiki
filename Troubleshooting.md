### Troubleshooting

**I added a course and a section, but I cannot view the section in the sections
dropdown when attempting to view feedback.**

- This is expected behaviour. A section will not show up as having feedback if
  it is inactive; a section is activated by having a TA assigned to it.

**I can't log into `psql` using the account I created.**

- By default, `psql` relies on peer authentication on login (this is why you
  usually `su postgres` before running `psql`). Update the following line in
  your `pg_hba.conf` file:

	  # before
      local      all	postgres	peer

      # after
      local	     all	postgres	md5

  If you still can't log in, try running:

     `postgres=> ALTER USER some_user WITH LOGIN;`

**I can't access the application on the specified port.**

- 99% of the time, this is a firewall issue. If you're using an application
  firewall (default on Mac OS, Windows), whitelist the python2 process.
  
  If you're using a stateful firewall, whitelist incoming and outgoing TCP
  traffic on the specified port (default 8888), with source and destination
  whitelists as appropriate and necessary.

**The application won't run without superuser privileges when I try to run it on
port 80.**

- This is normal behaviour enforced by most modern OSes. Normally, this
  application should be run behind a web server proxy (normally, behind Nginx or
  Apache).

  Please read your web server's documentation to learn how to do this.

**I'm getting `403: Forbidden` statuses when I try to view pages served by the
application.**

- Normally, this is caused if incorrect permissions are set on the `assets/`
  directory. Make sure that the user running the Python process has recursive
  read permissions on that directory.
