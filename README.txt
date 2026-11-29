UJICERDAS ONLINE - STARTER

1) Open index.html in a text editor (Notepad, VS Code, etc.).
2) Find CONFIG lines near the top of the script:
   SUPABASE_URL='PASTE_PROJECT_URL_HERE'
   SUPABASE_KEY='PASTE_PUBLISHABLE_KEY_HERE'
   Replace placeholders with your Project URL and Publishable key.
3) In Supabase Dashboard > SQL Editor, run the full supabase.sql file.
   It recreates only the UJICERDAS-specific policies. Do not put any secret/service-role key in the HTML.
4) This starter is for a first test. It requires hosting (e.g. Vercel) to work across devices.
5) Teacher: register/login; create an exam and upload PDF or DOCX.
   Student: enter name/class/code and open the document; answers remain on paper.

Security notes: Teacher signup may require email confirmation depending on Supabase settings.
This is a starter, not yet hardened for a production exam. Test using dummy documents first.
