# Medical Store Website Demo — Implementation

- Static page (no server actions), exported as one self-contained `index.html` with inlined assets. That export is included in this repository, so this demo can be opened/hosted anywhere as-is.
- For a real client, the same front end is personalised (store name, area, real catalogue starter list, real WhatsApp number) and connected to a private sheet/admin the customers never see.

## Rebuild notes

- Recreate public pages first (responsive, dark/light where applicable), then owner-gated admin, then automation queues.
- Keep sample/demo labelling until real client details replace samples.
- Verify admin-to-public sync yourself before calling any change done; test phone, tablet and desktop.
- Never put real patient/customer data, secrets or personal contact details in git.
