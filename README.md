# Cap d’Or website

The website for Cap d’Or, a restobar in Downtown Cairo since 1908: menu, events, booking requests and how to find us.

The whole site is one file, `index.html`. Everything the team edits (opening hours, address, menu, prices, events, optional photos) is in the block marked **EDIT EVERYTHING HERE** near the top of the script.

- **Events:** add `{ date: 'YYYY-MM-DD', time: 'HH:MM', title: '…', desc: '…' }` to `EVENTS`. Past dates show as “Event Over” automatically.
- **Bookings:** requests go to Instagram DMs. Set `whatsapp` in `CONFIG` to send them to WhatsApp instead.
- **Photos:** set `photos.hero`, `photos.place` or `photos.room` to an image path to replace the drawn art.

Hosted with GitHub Pages from the `main` branch.
