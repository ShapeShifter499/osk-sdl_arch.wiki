## List of tested devices and settings to get osk-sdl fully working on those devices.

### HP Pro Tablet 408 G1
Graphics driver: i915
Drivers required for touchscreen: i2c_hid, i2c_hid_acpi, hid_multitouch
```
/etc/mkinitcpio.conf
MODULES=(i915 hid_multitouch i2c_hid i2c_hid_acpi)
```
Recommended to add ```osk_kms=i915``` to kernel command line for issues that may crop up loading the graphics driver to early

### Surface Go
Graphics driver: i915
Drivers required for touchscreen: intel_lpss, intel_lpss_pci, i2c_hid, i2c_hid_acpi, hid_multitouch
```
/etc/mkinitcpio.conf
Modules=(i915 hid_multitouch i2c_hid i2c_hid_acpi intel_lpss intel_lpss_pci)
```
Recommended to add ```osk_kms=i915``` to kernel command line for issues that may crop up loading the graphics driver to early