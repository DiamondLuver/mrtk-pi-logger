# Log a u-blox receiver on a Raspberry Pi

This guide runs the UI on a Raspberry Pi with a u-blox receiver on its USB
port, records the receiver's raw UBX data to hourly files, and reaches the UI
from a phone or laptop anywhere through [Tailscale](https://tailscale.com/),
without opening a port to the internet.

You need:

- A Raspberry Pi 4 or 5 with a **64-bit** OS (the image is published for
  `linux/arm64`), and Docker.
- A u-blox ZED-F9P (or another receiver that outputs UBX) on a USB port.
- A Tailscale account, and the Tailscale app on the phone.

## 1. Find the receiver

```bash
ls -l /dev/serial/by-id/
# usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver-if00 -> ../../ttyACM0
```

Use the `by-id` path below. `ttyACM0` can change to `ttyACM1` after a reboot
or a replug; the `by-id` name does not.

## 2. Run the container

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER   # log out and back in

git clone https://github.com/DiamondLuver/mrtk-pi-logger.git ~/mrtk && cd ~/mrtk
mkdir -p workspace data
cp .env.example .env
sed -i "s/^MRTK_AUTH_TOKEN=.*/MRTK_AUTH_TOKEN=$(openssl rand -hex 32)/" .env
chmod 600 .env
```

Keep the token in a password manager: the UI asks for it once per browser.

Edit `.env`: set `GNSS_DEVICE` to the `by-id` path from step 1, and
`PUID` / `PGID` to the output of `id -u` / `id -g`. The settings are in
[`docker-compose.yml`](docker-compose.yml).

```bash
docker compose up -d
docker compose logs | grep "Access token"   # should say: on
```

## 3. Reach it through Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale serve --bg --https=443 http://127.0.0.1:8080
tailscale serve status
```

`tailscale serve` asks you to turn on HTTPS certificates for the tailnet the
first time. With `--bg` it keeps serving across reboots.

Sign in to the Tailscale app on the phone with the same account, then open
`https://<pi-name>.<tailnet>.ts.net` and enter the token.

## 4. Record the UBX data

1. **Streams → Add Stream**. Set **Input** to **Serial**, `ttyACM0:115200`,
   with no outputs, and start it. **Messages** shows what arrives.
2. In the **Receiver** tab, pick the **Raw observations (ZED-F9P)** preset
   (UBX-RXM-RAWX and RXM-SFRBX), **Apply**, then **Save to boot**.
3. Stop the stream and add a **File** output:

    ```
    /workspace/rover_%Y%m%d%h.ubx::T::S=1
    ```

    One file per hour (`::S=1`), with a time tag (`::T`) so it can be
    replayed in real time. Add a **TCP Server** output (`:9001`) as well to
    feed Real-time or the Monitor at the same time.

4. Start the stream. The files land in `~/mrtk/workspace/` on the Pi.

**Tools → Conversion → RINEX Converter** turns them into RINEX for
Post-processing. [Configure a receiver and serve its stream](https://h-shiono.github.io/mrtklib-docker-ui/guides/receiver-streams/)
has more on each step.

Raw UBX at 1 Hz is in the order of 1 GB a day; on an SD card, prefer a USB
SSD for `~/mrtk/workspace`, and watch the free space.

## Security checklist

Anyone who can use the UI can start `mrtk`, read `/data`, write `/workspace`
and read the credentials stored there
([Security and network access](https://h-shiono.github.io/mrtklib-docker-ui/deployment/security/)). This setup puts
three layers in front of it: the port on `127.0.0.1`, Tailscale, and the
token.

- **Serve, not Funnel.** `tailscale serve` is reachable from your tailnet
  only; `tailscale funnel` puts the service on the public internet. Never run
  `funnel` for this port. A port takes whichever of the two was configured
  last, so check both:

    ```bash
    tailscale serve status
    tailscale funnel status    # must not list the Pi's port
    ```

    Any tailnet member may use Funnel by default (the `funnel` node attribute
    targets `autogroup:member`); remove that attribute in the tailnet policy
    if you do not use Funnel at all.

- **Keep the port on `127.0.0.1`.** Do not set `MRTK_BIND=0.0.0.0` and do not
  forward 8080 on the router. Then Tailscale Serve is the only way in, and
  nothing on the Pi's local network can reach the UI.

- **Keep the token.** Every device in the tailnet can reach the Serve URL by
  default, and so can anyone you [share the Pi with](https://tailscale.com/kb/1084/sharing).
  The token stops them from using it.

- **Restrict the tailnet policy.** A new tailnet lets every device reach every
  other. To let only your own devices reach the Pi, add an `acls` section in
  the admin console (Access controls). Once an `acls` section exists, all
  traffic it does not accept is denied, so list everything else you still
  need:

    ```json
    {
      "acls": [
        { "action": "accept", "src": ["you@example.com"], "dst": ["pi-name:443"] }
      ]
    }
    ```

- **Key expiry.** Tailscale keys expire after 180 days by default, and the
  Pi then drops off the tailnet until someone signs it in again. Disabling key
  expiry for the Pi (Machines → ⋯ → Disable key expiry) keeps it reachable,
  at the cost of the periodic re-authentication. If you disable it, remove the
  Pi from the tailnet when you retire or lose it.

- **Stream ports stay inside.** A TCP Server output (`:9001`) listens inside
  the container only. Do not publish it unless another machine needs it, and
  then on the Tailscale address, not `0.0.0.0`.

- **Certificate names are public.** The HTTPS certificate for
  `<pi-name>.<tailnet>.ts.net` is recorded in public Certificate Transparency
  logs. That reveals the name, not access; pick a device name that does not
  matter if seen.

## When something does not work

- **The page loads but consoles and charts stay empty.** The live views use
  WebSockets. Check `tailscale serve status` and open the page on the Pi with
  `curl -I http://127.0.0.1:8080` to tell Tailscale from the UI.
- **The stream does not open `ttyACM0`.** Check the `by-id` path in
  `docker-compose.yml` and that the receiver was plugged in when the container
  started; after replugging, `docker compose restart`.
