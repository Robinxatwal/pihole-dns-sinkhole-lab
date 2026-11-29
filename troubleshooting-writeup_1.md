# Troubleshooting Notes

Four problems came up during this build. Each one is written up with the symptom, how I diagnosed it, and the fix.

## 1. VM would not start: "AMD-V is disabled in the BIOS"

**Symptom:** VirtualBox refused to power on the VM with `VERR_SVM_DISABLED`. In the VM's Processor settings, the PAE/NX and Nested VT-x/AMD-V options were greyed out.

**Diagnosis:** Greyed-out virtualization options meant the host was not exposing hardware virtualization at all, so no VirtualBox setting could fix it. The cause was at the firmware level.

**Fix:** Rebooted into UEFI Firmware Settings (Shift + Restart, Troubleshoot, Advanced options), enabled SVM Mode, and saved. The VM then booted normally. I also set the Processing Cap back to 100%, since a lower cap triggered an "Invalid settings" warning.

**Takeaway:** When a hypervisor error mentions the BIOS, check the firmware before touching VM settings.

## 2. Pi-hole installer froze at "Installing Pi-hole dependency package"

**Symptom:** The one-line installer (`curl ... | bash`) hung with no output, and Ctrl+C did nothing. Earlier attempts had also failed with "Could not resolve host" because I mistyped the URL (`http;/` and `https:/` instead of `https://`).

**Diagnosis:** A ping to 8.8.8.8 worked, so the network was up. The one-line installer hides its progress, so I could not see what it was waiting on.

**Fix:** Reset the VM, then ran the installer manually: `apt update`, cloned the Pi-hole repository with git, and ran `basic-install.sh` from the `automated install` folder. That version printed enough detail to follow along, and it completed.

**Takeaway:** When a piped installer hangs silently, run the script directly so the output is visible.

## 3. Blocking test returned a real address

**Symptom:** After installing, `nslookup doubleclick.net 127.0.0.1` returned a real IP address, which looked like Pi-hole was not blocking.

**Diagnosis:** The blocklist had loaded correctly (72,526 domains after `sudo pihole -g`). `sudo pihole -q ads.doubleclick.net` then showed 0 matches, which meant the domain I picked simply was not on the list. A "can't find" reply for it meant the name did not exist, not that it was blocked. My first reading of that result was wrong.

**Fix:** Confirmed the pipeline with a controlled test: added a deny rule (`sudo pihole deny doubleclick.net`), and the same lookup returned `0.0.0.0`. Control lookups for `google.com` and `github.com` still resolved normally.

**Takeaway:** A failed lookup is not proof of blocking. Check whether the domain is actually on a list, and test with a before/after comparison.

## 4. Dashboard would not open from Windows

**Symptom:** Typing `http://localhost:8080/admin` showed a web search page, and typing it at the VM console returned "No such file or directory".

**Diagnosis:** The address was going into the wrong place twice. At the console, Linux treated it as a command. In the browser, it was typed into the search box inside a web page instead of the address bar. `systemctl status pihole-FTL` confirmed the service was running throughout, and the VirtualBox port-forwarding rule (host 8080 to guest 80) was correct.

**Fix:** Entered the URL in the browser's real address bar (Ctrl + L), and the dashboard loaded.

**Takeaway:** Confirm the service is healthy on the server first, then check that the client is actually using the right entry point.
