# UPS (NUT) status with Discord notification

⚡ **Purpose**
Query a **UPS** through **NUT** (`upsc`) and send a **summary status** to **Discord** (webhook): model, battery charge, runtime, applied load, input and output voltage, power, status.

---

## 🧩 How it works (summary)
1. Retrieve all metrics with:
   ```bash
   upsc apc@localhost
   ```
2. Extract the key fields (with `grep`/`awk`/`cut`):
   - `battery.charge`, `battery.runtime`, `ups.load`, `ups.status`, `input.voltage`, `output.voltage`, `ups.power`, `device.model`.
3. Build a **multi-line message** and send it to **Discord** with `jq` and `curl`.

---

## ✅ Requirements
- **NUT** (Network UPS Tools) installed and configured.
- A **UPS** reachable under the identifier **`apc@localhost`** (APC Smart-UPS 750 on the PVE host; adapt if needed).
  Quick test:
  ```bash
  upsc apc@localhost | head -n 20
  ```
- **Outbound HTTP** access to Discord.
- **`jq`** installed (needed to serialize the JSON):
  ```bash
  apt update && apt install -y jq
  ```

---

## 🔧 Variables (in the script)
| Variable | Default | Description |
|-----------|----------------------------------------|-------------|
| `WEBHOOK` | `<WEBHOOK_URL>` | URL of the destination **Discord webhook**. |

> ℹ️ For another UPS name: replace `apc@localhost` in the script with your NUT identifier (e.g. `ups@127.0.0.1`).

---

## 📦 Installation
1. Copy the script into your scripts folder (e.g. `/home/scripts`):
   ```bash
   install -m 0755 check-ups.sh /home/scripts/check-ups.sh
   ```
2. Edit the script and **set** the `WEBHOOK` variable.
3. Check `upsc`:
   ```bash
   upsc apc@localhost | egrep 'battery.charge|battery.runtime|ups.load|ups.status|input.voltage|output.voltage|ups.power|device.model'
   ```

> 💡 `/home/scripts` is the reference folder for scripts.

---

## ▶️ Manual use
```bash
/home/scripts/check-ups.sh
```
- Sends a status message **immediately** to the target Discord channel.

---

## ⏱️ Scheduling (cron): periodic status
Example: **every 6 hours** (minute 6), as deployed on the PVE host:
```cron
6 */6 * * * bash /home/scripts/check-ups.sh
```
- To keep a log on the host:
  ```cron
  6 */6 * * * bash /home/scripts/check-ups.sh >> /var/log/check-ups.cron.log 2>&1
  ```

---

## 🔔 Discord message format
Example payload (the message text is in French, as in the script):
```
** ⚡️ Status UPS ⚡️ **
🖥️ Modèle : <device.model>
🔋 Charge batterie : <battery.charge> %
⏳ Autonomie estimée : <battery.runtime> sec
⚡ Charge appliquée : <ups.load> %
🔌 Entrée : <input.voltage> V
 ⚡ Sortie : <output.voltage> V
🔋 Puissance : <ups.power> VA
💡 Statut UPS : <ups.status>
```
- Compatible with the **2000 character limit**; the message stays short.

---

## 🧰 Troubleshooting
- **No `upsc` output**:
  - Check the **NUT configuration** (`upsd`, UPS name, permissions).
- **Nothing in Discord**:
  - Check `WEBHOOK`, outbound network/DNS, `curl` errors.
- **Empty fields**:
  - Some UPS models do not provide `ups.power` or `output.voltage`. Adapt the display if needed.

---

## 🔒 Security and impact
- The script is **read-only** (no shutdown or command sent to the UPS).
- The Discord webhook is a **sending secret**: protect the file and limit its permissions (`chmod 0755`, or `0600` if you store secrets).

---

## ✨ Suggested improvements (optional)
- Add a **state file** to avoid sending the same status too often when nothing changes.
- Add an **alert threshold** (e.g. battery < 40%, runtime < 600 s) with a **cooldown**.
- Attach a **log file** (`curl -F`) for archiving on the Discord side.
- Use `jq -Rs` for sending, to force multi-line escaping like your other scripts.

---

## 🗑️ Uninstall
```bash
crontab -e # remove the entry if added
rm -f /home/scripts/check-ups.sh /var/log/check-ups.cron.log
```

---

## 📄 License
Internal use. Adapt to your security policy.
