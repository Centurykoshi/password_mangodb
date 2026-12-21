# Locker

Locker is a small React prototype for entering and viewing records in a MongoDB-backed table. It demonstrates an add/edit/remove workflow, not secure credential storage.

> **Demo only.** Never enter real passwords. Masking in the table only changes what is displayed. This prototype should not be hosted as a personal or shared vault.

## Walk through the demo

![Local Locker prototype with numbered red arrows pointing to the form, the Save control and a masked synthetic example row.](docs/images/locker-demo.jpg)

1. **Entry form:** the top field is for the website, the middle field is for the account name, and the bottom field is for a made-up example value. Use a domain reserved for examples, such as `example.invalid`. The eye icon next to the field changes whether the text is visible.
2. **Save:** the button submits the form. It checks that all three fields are filled in and that the website looks valid. The app then expects a local backend to store the record.
3. **Data:** the list shows the website, account name and a masked value. The eye icon on a row toggles visibility. The UI also has row actions for copying the example value, editing an entry and removing it. Those actions are not exercised in the screenshot.

This is a screenshot of the real local frontend with a synthetic in-browser fixture. The database was not started or contacted; the value was masked before capture.

## Run the frontend locally

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. The frontend expects a backend at port 3000; the backend lives in the existing `backned/` directory. To work on persistence in development, use a disposable backend and database with only made-up records. Do not commit local secret settings, point the prototype at a real credential store, or expose it to the internet.
