# Kinross Private Parking Registration

## Purpose

This is a static parking registration site for entering a vehicle licence plate and submitting it to the parking service. The repository contains browser-only HTML and JavaScript; it does not include an application server or database.

## How it works

`index.html` is the registration entry point. It accepts a client code and an optional licence plate, then links to `parking.html` with these query parameters:

- `client-code`
- `plate`

`parking.html` reads those parameters and presents the vehicle registration form. Submitting the form sends the registration data by POST to `https://www.valprkg.com/FormData1`. The submitted fields include `name` (the client code), `plate`, `provorstate`, and `punits` (parking days).

## Local preview

Serve the repository directory with any static HTTP server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/` and visit `parking.html` through the form. To test pre-filled parking details directly, use a URL such as:

```text
http://localhost:8000/parking.html?client-code=12345&plate=ABCD%20123
```

## GitHub Pages deployment

The site is static and is hosted through GitHub Pages. Push the HTML and the repository's `CNAME` file to the configured Pages branch. The `CNAME` file contains `parking.mattread.ca`, so the custom domain should point to GitHub Pages as configured for that domain.

## QR use

The entry page can generate a QR code for `https://parking.mattread.ca/parking.html`, including the entered `client-code` and `plate` values. The QR code can be scanned to open `parking.html` with those values pre-filled.

## Configuration and notes

- Client codes and licence plates are supplied in URLs or entered in the browser; they are not generated or stored by this repository.
- The external registration endpoint is fixed in `parking.html`.
- The page loads its stylesheet and QR-code library from public CDNs.
- No credentials, API keys, or secrets are required or included in the repository.
