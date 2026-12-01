How to connect to Wi-Fi in FIPS mode
####################################

You can connect to Wi-Fi networks on a FIPS-enabled machine, provided the
network is compatible with `FIPS 140-3 <https://csrc.nist.gov/pubs/fips/140-3/final>`_
requirements. Wi-Fi uses encryption. On
Ubuntu, the ``wpa_supplicant`` package handles this, linking against the system
OpenSSL library.

When operating in FIPS mode, you can only use FIPS-approved algorithms.
Specifically, the WPA2 security protocol for Wi-Fi networks (specified in IEEE
802.11i-2004) requires Pre-Shared Key (PSK) networks to compute a shared
secret based on the SSID network name and the password. It uses the PBKDF2-SHA1
hash function, with the SSID as the salt.
`NIST SP800-132 <https://csrc.nist.gov/pubs/sp/800/132/final>`_ specifies the minimum
security parameters for PBKDF2: a minimum key length of 8 characters and a
minimum salt length of 16 characters.

This means that for WPA2 networks, the SSID must be at least 16 characters
long, and the password must be at least 8 characters long (which aligns with
WPA2 specifications).

Troubleshooting connection failures
===================================

The length requirements above apply to WPA2-Personal networks that use a
pre-shared key (PSK). WPA2-Enterprise (802.1X/EAP) and WPA3 use different
authentication methods, so these PSK length checks do not diagnose those
connection types.

If the SSID and password meet the stated length requirements but the
connection still fails, the length checks alone do not identify the cause.
For example, an ASCII SSID of 19 characters and a 14-character password both
exceed the thresholds above. Check the network security type and review the
NetworkManager logs:

.. code-block:: console

   nmcli --fields IN-USE,SSID,SECURITY device wifi list
   sudo journalctl -b -u NetworkManager --no-pager

If the SSID contains non-ASCII characters, its displayed character count may
differ from the number of bytes used as the SSID value. The SSID is the salt
input for the WPA2-Personal key derivation, so its encoded length is relevant.

A VPN failing to start after switching to a wired connection is a separate
issue from Wi-Fi association. In that case, investigate the VPN client and
its service logs independently.
