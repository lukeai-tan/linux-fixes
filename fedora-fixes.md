# Fedora Linux fixes

## Wi-Fi stops working after waking from sleep

Reload the `ath11k` Wi-Fi driver, then check the network device status.

**Applies to:** Wi-Fi hardware using the `ath11k_pci` driver.

**Caution:** This temporarily disconnects Wi-Fi.

```bash
sudo modprobe -r ath11k_pci ath11k_core
sudo modprobe ath11k_pci
nmcli device status
```

**Check:** Reconnect to Wi-Fi if needed and confirm that you can access the internet.

**Reference:** [Dell XPS 13 (9310) — ArchWiki](https://wiki.archlinux.org/title/Dell_XPS_13_%289310%29)

## Internet access fails after disconnecting Cisco VPN

Restart the DNS resolver. This fix is intended for cases where Wi-Fi remains connected but DNS resolution stops working after disconnecting the VPN.

```bash
sudo systemctl restart systemd-resolved
```

**Check:** Confirm that websites load again.

**Note:** Requires `systemd-resolved` to be in use.

## External monitor stays dim despite brightness being at 100%
Restart KDE Plasma’s power-management service to restore brightness.

Applies to: KDE Plasma when an external monitor stays dim even though the brightness slider shows 100%.
```bash
systemctl --user restart plasma-powerdevil.service
```
Check: Confirm that the monitor returns to its normal brightness.

Prevention: Try setting System Settings → Power Management → Display and Brightness → Dim automatically → Never, then click Apply.

Note: This workaround restored brightness on my system.
