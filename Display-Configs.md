This page will provide some sample config files that can be uploaded to your device to quickly get some viewable data, or learn how different results can be achieved. 

There are different file types available on CANgage:

**BIN** files are backups of the entire user data flash memory on the device, so they will contain both the display config and any required font files that are associated with those configs. Be aware that restoring one of these files will completely clear any config or files you have already uploaded to your device. These must be imported by using the Backup & Update functions on the [Status page](https://github.com/IndyJoeA/CANgage?tab=readme-ov-file#status-page). It's recommended to use the TDS3A files for the T-Display-S3 AMOLED and TDS3L files for the T-Display-S3 LCD, since these devices have different resolutions.

**JSON** files are text files and only contain the display config. These must be imported from the [Display page](https://github.com/IndyJoeA/CANgage?tab=readme-ov-file#display-page) with the Import button. These files do not contain fonts so they will need to be reconfigured to use the built-in fonts, or fonts you have uploaded separately.