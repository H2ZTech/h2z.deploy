# Changelog

Machines installed with `install.sh` look for new commits on `main` of this repo; an update then pulls the
current `:latest` images. When only an image changed, add a line here so those machines see the update.

## 2026-12-25
- Root cause alarms: when several access points or cameras drop because of one fault, one alarm names the fault (a switch,
  a cabinet, or a batch that went offline together) and lists the affected devices, instead of one alarm per device.
  A single offline device is reported as before. The check starts about two minutes after the update.

## 2026-12-24
- AI model page: the engine that runs the AI tasks can be chosen. OpenCode stays the default, so nothing changes until
  somebody picks another one. New is pi, which uses less memory; it has no web search and does not run DeepSeek models.
  Before going back to an older AI image, choose OpenCode again: older images do not know pi.
- Switch readings: click a switch on the switch map to see its temperature, power supplies, fans, CPU, memory, PoE and port
  errors, read with the saved read-only SNMP account. Problems are marked in red, and values the switch does not offer are
  marked as not provided.
- AI troubleshooting gets the same switch readings, so it no longer asks for a port number or an SNMP community. The
  account itself is never given to the AI.
- Offline AP port search: when the controller gives no MAC for an AP, it is looked up by the AP's last IP in ARP and DHCP
  records, and ports found that way are listed only as possible. APs that are connecting are searched too, the result
  shows what the controller returned for each AP, and switches with nothing connected except the uplink are named.
- Topology discovery: a run that was not approved no longer marks the earlier results as unfinished.
- Offline APs: a button on the wireless controller card searches the controller and the switches (view commands only) for
  the switch port of each offline AP, and lists confirmed and possible ports separately.
- Alarm when an AP goes from online to offline for more than 5 minutes, with its last known switch port. It closes by
  itself when the AP is back. APs that are already offline do not raise it.
- Switch map: long names no longer cover the device counts, a legend explains the port colors (link speed), and ports in
  use by devices that are not in the device list are counted.
- Wireless controller: APs that are registered on the controller but offline now count on Overview, on the AP page, in
  the device list and in the online rate, and carry the name they have on the controller.

## 2026-12-23
- Switch SNMP: switches that already have SNMP on, but whose community string this system lost (for example after a
  reinstall), can be read again. The earlier string is read back if possible; otherwise a change request adds a new one,
  and still has to be approved and executed by a person.
- Wireless controller: the AP list is read from the H3C controller (read only), so offline APs are shown.
- Frontend: a page title with untranslated Chinese no longer freezes the English interface.
- Frontend: a browser tab in the background releases its event streams, so approvals and other clicks no longer
  get stuck when several tabs of the same site are open.
- AI: OpenRouter (Muse Ember 1.1) can be chosen on the AI model page; OpenCode 2.6.7.
