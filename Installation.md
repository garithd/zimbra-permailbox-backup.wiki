# Python Library Requirements:
os, sys, getopt, ldap, subprocess, datetime, time, re, shutil, urllib2, pynsca, requests, logging

All should apt-get installable except for pynsca which is used for Nagios passive checks. You can grab that here -> https://github.com/djmitche/pynsca.

# Configuration

At the top of zimbra_permailbox_backup.py there is a configuration section. You will need to configure:

1. "auths" which is the ldap configuration (su - zimbra -c 'zmlocalconfig -s | grep ldap_root_password')
2. "zimbraauths" which is the login for the admin frontend. ie. https://mailserver.example.com:7071
3. "mailbackuptopdir" which is where all your backups will live.

==============================================
``## LDAP Auth
auths= {
        # eg. "mailserver.example.com":"ldapsecret",
        "FQDN_OF_MAILSERVER_1":"PASSWORD",
        "FQDN_OF_MAILSERVER_2":"PASSWORD"
}

## Zimbra admin login. Login for https://mailserver.example.com:7071
zimbraauths= {
        # eg. "mailserver.example.com":"adminsecret"
        "FQDN_OF_MAILSERVER_1":"PASSWORD",
        "FQDN_OF_MAILSERVER_2":"PASSWORD"
}

## OPTIONAL: NSCA enabled (passive checks) nagios server config
nagioshosts= {
        # eg. "mailserver.example.com":"monitor.sub.example.com",
        "FQDN_OF_MAILSERVER_1":"FQDN_OF_NAGIOS_SERVER_1",
        "FQDN_OF_MAILSERVER_2":"FQDN_OF_NAGIOS_SERVER_2"
}

## OPTIONAL: Nagios service. The passive check enabled service configured in nagios
service="mailbox_backups"

## Backup directory. Where the backups go.
mailbackuptopdir="/mailbackups/"

## Logfile. Add to logrotate?
logfile='/var/log/zimbra_permailbox_backup.log'``
==============================================
