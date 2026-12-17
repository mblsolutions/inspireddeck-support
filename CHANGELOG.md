## v3.1.8
+ Tickets
    + None
+ Changes
    + Updated JavaScript dependencies to resolve 38 security advisories, including all high and critical findings from the Yarn audit.
    + Addressed 35 of 39 upstream GitHub Dependabot alerts, including ten tied to an unused node-forge override and lockfile entry.
    + Deferred seven remaining low and moderate advisories in Vue 2 and legacy build dependencies to a separate migration.
    + Verified a frozen Yarn install and smoke-tested SweetAlert, Sass, and SockJS. Composer reported no advisories. The production build still hits the pre-existing Laravel Mix and webpack compatibility error, also reproduced on `master`.
