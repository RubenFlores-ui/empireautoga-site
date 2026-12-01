# Empire Auto Group website

- `public/` — the website (`index.html`) and the private inventory admin (`admin/`).
- `netlify/functions/` — the small backend that stores inventory and photos (Netlify Blobs).

## Netlify environment variables
| Name | What it is |
|---|---|
| `ADMIN_PASSWORD` | Password for /admin |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name (for video uploads) |
| `CLOUDINARY_UPLOAD_PRESET` | Unsigned upload preset name in Cloudinary |

Inventory is edited at **/admin**. VIN decoding uses the NHTSA vPIC API.

## Netlify forms — delete entries, never the form
To remove submissions (for example credit applications), open the form in Netlify → Forms and delete the
individual entries. Deleting the form itself removes it from the site until the next publish, and its
email notifications have to be set up again. Email notifications: contact, car-finder, rental-request,
application-alert. Never add one for credit-application (it holds SSNs).
