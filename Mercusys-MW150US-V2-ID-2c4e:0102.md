Mercusys MW150US V2

After some trial and error my Mercusys MW150US V2 is working in a stable setup in AP mode with Kernel 3.8.0-19-generic i386.

Ubuntu 13.04 (GNU/Linux 3.8.0-19-generic i686) running in VirtualBox with 128MB RAM.

The driver version that i cloned from Iwfinger's repo is: v4.1.4_6773.20130222

Note that i use Iwfinger's hostapd that is included in the driver.

I needed a low RAM i386 Kernel, this way i could run the whole VM with 128MB RAM as an AP on my computer in VirtualBox.

This is my hostapd.conf

################################

interface=wlan0

ctrl_interface=/var/run/hostapd

ssid=rtwap

channel=10

wpa=1

wpa_passphrase=76543210

uuid=12345678-9abc-def0-1234-56789abcdef0

device_name=RTL8188EU

manufacturer=Realtek

model_name=RTW_SOFTAP

model_number=WLAN_CU

serial_number=12345

device_type=6-0050F204-1

os_version=01020300

config_methods=label display push_button keypad

driver=rtl871xdrv

beacon_int=100

hw_mode=g

ieee80211n=1

wme_enabled=1

ht_capab=[SHORT-GI-20][SHORT-GI-40]

wpa_key_mgmt=WPA-PSK

wpa_pairwise=CCMP

max_num_sta=8

wpa_group_rekey=86400

################################

Thank you Iwfinger for your time and work!