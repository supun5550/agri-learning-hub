AGRI LEARNING HUB — VERCEL DEPLOYMENT PACKAGE

WHAT THIS PACKAGE DOES
- Publishes the current responsive website as a public static site.
- Students can open the site using a normal web link.
- Documents remain on Google Drive (or another cloud provider); the website stores links only.

IMPORTANT: CURRENT PROTOTYPE LIMITATIONS
- Resource records are saved in the visitor's browser localStorage. They are NOT shared between students/devices.
- The demo admin password is visible in the source and is NOT secure. Do not use it to protect real admin access.
- Sample resource links are placeholders. Replace them with real share links before launch.
- This package is suitable for publishing a visual preview, not yet for a live shared resource library.

PUBLISH TO VERCEL
1. Create/sign in to a Vercel account at https://vercel.com/.
2. Create a GitHub repository (for example: agri-learning-hub).
3. Upload index.html and vercel.json from this folder to the repository's root.
4. In Vercel, choose Add New > Project and import that GitHub repository.
5. Keep the framework preset as Other. No build command is needed; set the output directory to ./ (or leave the default for a static project).
6. Click Deploy. Vercel will provide a public URL ending in vercel.app.

BEFORE REAL STUDENTS USE IT
Connect a shared database (for example Supabase) and proper admin authentication. Set database rules so the public can read approved resources, while only authenticated admins can add/edit/delete. Never place a Supabase service-role key in browser code. The current demo password is not secure.

GOOGLE DRIVE LINKS
For documents intended for public access: Drive > Share > General access > Anyone with the link > Viewer > Copy link. Only share material you are permitted to distribute. For restricted documents, use an authenticated access design rather than public links.
