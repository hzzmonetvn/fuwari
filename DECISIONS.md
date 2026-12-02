# Decisions

- Set Astro's canonical site URL to `https://hzzmonet.io.vn/` so generated sitemap, RSS, and canonical URLs use the intended domain. Kept the existing static Astro build rather than adding a framework adapter; Cloudflare Pages can build and serve the static output.
- Added About, Contact, Privacy, and Terms information to navigation/footer to make key site information discoverable. Used the existing GitHub and Telegram profiles as contact methods because no public email was provided.
- Marked obvious Fuwari demonstration posts as drafts instead of deleting them, preserving them for reference while keeping them out of the public blog until replaced by original content.
- Added the Google AdSense loader to the shared layout using the provided publisher ID. Kept placement in AdSense rather than hard-coding ad units into posts.
- Added an English KeyboxHub introduction focused on lawful research, authorization, and protecting device credentials; kept it informational and avoided instructions for using shared credentials to bypass integrity checks.
- Replaced the homepage banner with `bg.jpg` from `hzzmonetvn/keyboxhub-web` and disabled the old Honkai artwork credit because it no longer describes the displayed image.
- Kept the existing Fuwari homepage layout, Roboto typeface, violet accent, and banner artwork during a polish pass; normalized the global font sizes and narrowed broad transitions to opacity/transform where appropriate.
- Did not create a GitHub Actions deploy workflow: Cloudflare Pages was said to already exist, and connecting GitHub through the Cloudflare dashboard avoids storing deployment credentials in the repository.
- Earlier push and build validation were blocked by missing GitHub HTTPS credentials and existing validation errors; the current polish build succeeds. Push status is tracked per change.
- Documented the self-hosted AdGuard Home DNS service using observed Caddy routing and active ports; linked its blocklist to the user's HzzMonet Blacklist repository instead of listing individual upstream filters, and described encrypted DNS endpoints and privacy limits without publishing internal management details or access tokens.
