# cosmos-efi-stub

No boot menu exists by design: UEFI loads the kernel image directly (CONFIG_EFI_STUB); only the kernel log appears.

Atlas package `com.cosmos.bootloader.efi-stub` (`kind: tool`). Install and select in Cosmos tty1:

```sh
atlas install efi-stub
bootloader set efi-stub
```

Default config templates (upstream formats) live in `.config/` in this repo;
the installed copy is under `app/.config/`.
