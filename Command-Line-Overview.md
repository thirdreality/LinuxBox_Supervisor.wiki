### Command Line
Full path: _/usr/local/bin/supervisor led red_, In actual use, the full path can be omitted.



| No. | Command                              | Description                      | Remarks                                                                                                        |
|-----|--------------------------------------|----------------------------------|----------------------------------------------------------------------------------------------------------------|
| 1   | supervisor led red                   | Switch LED effect, for testing   | Options: reboot, power_off, normal, network_error, network_lost, startup, red, blue, yellow, green, white, off |
| 2   | supervisor zigbee zha                | Switch Zigbee to ZHA mode        |                                                                                                                |
| 3   | supervisor zigbee z2m                | Switch Zigbee to Z2m mode        |                                                                                                                |
| 4   | supervisor zigbee scan               | Zigbee pairing                   | ZHA mode uses long live token to send REST API; Z2M mode uses mosquitto-pub to send commands                   |
| 5   | supervisor zigbee update             | Force Zigbee firmware update     |                                                                                                                |
| 6   | supervisor thread enable/disable     | Enable/disable thread            |                                                                                                                |
| 7   | supervisor thread enabled/disabled   | Notify thread working status     | Only marks status, used for synchronization between different modules                                          |
| 8   | supervisor setting backup            | System settings backup           | /lib/thirdreality/backup, up to 5 backups, oldest will be deleted if exceeded                                  |
| 9   | supervisor setting restore file_name | Restore system settings          | If file_name is not specified, the latest backup will be restored by default                                   |
| 10  | supervisor setting update            | New software installed           | Version cache cleared                                                                                          |
