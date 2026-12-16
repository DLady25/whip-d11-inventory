# d11_attachments

Weapon attachments in your hands, on top of `whip_gunny`.

- **Open:** right-click a gunny weapon that takes attachments, **Attachments**. If it is not drawn, it is drawn; the
  inventory closes, the character raises the weapon in an inspect pose (others see the same) and each mount point
  becomes a marker on screen.
- **Mount points:** sight, muzzle, barrel, grip, flashlight (the gunny categories the weapon has) and magazine (shows
  the magazine and its rounds only; in gunny an extended magazine is a magazine, swapped with R).
- **Attach / remove** from what you carry. The server writes `metadata.attachments` (+ `attachmentMeta`), the same
  state as gunny's workbench, and sends `whip_gunny:client:attachmentInstalled` / `attachmentRemoved` so gunny puts the
  component on or takes it off the drawn weapon. When the weapon is drawn again, gunny reapplies it from the metadata.
- **Camera:** a corner button switches first person / third person (long guns open in third person). Esc, Backspace or
  a click outside closes.

The catalogue is read at runtime from `whip_gunny/items/attachments.lua` (`shared/catalog.lua`). Weapons from packs
(`RegisterWeapon` with `attachments`) are not included. Nothing in gunny is changed.

## License

MIT.
