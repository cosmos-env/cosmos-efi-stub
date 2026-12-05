# cosmos-efi-stub

No boot menu exists by design: UEFI loads the kernel image directly (CONFIG_EFI_STUB); only the kernel log appears.

Atlas package `com.cosmos.bootloader.efi-stub` (`kind: tool`). Preview the menu in Cosmos tty1:

```sh
atlas install efi-stub
bootloader show efi-stub
```

## Upstream (1:1 reference)

- Official repo/site: https://github.com/torvalds/linux/tree/master/drivers/firmware/efi/libstub
- Upstream: Linux EFI stub (libstub)
- Screenshot: none exists — the EFI stub has no menu UI by design.

Default config templates (upstream formats) live in `.config/` in this repo;
the installed copy is under `app/.config/`.
