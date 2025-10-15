# 🧠 OBS Virtual Camera on Pop!_OS 22.04 LTS

If you’ve installed OBS Studio on Pop!_OS 22.04 and your **Virtual Camera** doesn’t show up in Zoom, Discord, or browsers — here’s how to fix it.

---

## ⚙️ 1. Install `v4l2loopback`

OBS Virtual Camera relies on a kernel module called `v4l2loopback`.

```bash
sudo apt install v4l2loopback-dkms v4l2loopback-utils

Then load the module manually:

sudo modprobe v4l2loopback devices=1 video_nr=10 card_label="OBS Virtual Camera" exclusive_caps=1

Check if the virtual device exists:

ls /dev/video*

You should see something like:

/dev/video10


---

🧩 2. Enable Virtual Camera for Flatpak OBS

If you installed OBS via Flatpak, it runs in a sandbox and cannot access /dev/video* by default.

Grant device and filesystem access:

flatpak override com.obsproject.Studio --device=all --filesystem=/dev

Then start OBS:

flatpak run com.obsproject.Studio

Now, in OBS, go to Controls → Start Virtual Camera.


---

✅ 3. Test the Virtual Camera

Check if the OBS camera device is recognized:

v4l2-ctl --list-devices

Expected output (example):

OBS Virtual Camera (v4l2loopback):
	/dev/video10

Select OBS Virtual Camera from the camera list — if it works here, it’ll work in apps like Zoom, Discord, or Google Meet.

Tested On: Pop!_OS 22.04 LTS
OBS Version: 32.01
