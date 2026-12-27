# Static deployment

Build with `npm ci --ignore-scripts`, `npm run check`, and `npm run build`.
Deploy `dist/` into a new release directory. Do not overlay it onto the legacy hosting webroot: retired HTML files must not remain publicly served. Preserve only separately required domain-verification files.

Include `retired-hosting.conf` inside the nginx server blocks serving QubeMC. It redirects retired hosting and article URLs to the current company description. Validate with `nginx -t` before switching the document root and reloading nginx. Keep the previous release and nginx configuration for rollback.

Anne's homepage and product components remain the source of the Autopilot presentation. `src/content/pages.json` contains About Us, contact, and the existing legal notices; do not restore the former hosting catalog.
