How to run it
Install Node.js LTS from nodejs.org.
Unzip, then double-click start.bat (or run ./start.sh).
Paste your free Gemini key when asked, then open http://localhost:3000.
What you still need to do
AI answers: get a Gemini key at aistudio.google.com/apikey. Without it the app starts but shows a setup message instead of answers.
Paying users: add your Razorpay keys to .env, set DEMO_PAY=0, and add the webhook URL described in the README. Leaving demo payments on lets anyone get Pro for free.
Real students: host the app on a server with HTTPS (Render, Railway or a VPS) so people can install it on phones and use voice and photo. The README covers this.
Syllabus content: only one sample chapter is loaded. Add your own chapter files to the kb/ folder, then restart.

If any error still appears, paste the exact text and which step it happened on, and I'll fix that specific problem.
