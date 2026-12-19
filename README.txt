A LITTLE SOMETHING FOR YOU - proposal website
=============================================

HOW TO OPEN
- Double-click index.html. It opens in your browser (Chrome, Edge, Safari, Firefox).
- Keep the four files together in one folder: index.html, song.mp3, scrap.jpg, letter-bg.jpg.
- Use it online the first time so the cursive fonts can load.
- Sound plays after the first tap. Turn the volume up (and silent mode off on iPhone).

HOW TO PUT IT ON THE INTERNET (so you can send her a link)
- Easiest: go to https://app.netlify.com/drop and drag this whole folder onto the page.
  You get a free link you can send. GitHub Pages or Vercel also work.

HOW IT FLOWS
1. White page with passcode keypad. Passcode: 000
2. Flower transition (with sound)
3. "I love you so much" page with the scrapbook picture. The song starts here
   (fades in) and a volume slider + mute button appear at the top right
4. Heart transition (with sound)
5. Love letter, two pages (Continue / Back)

HOW TO CHANGE THINGS (open index.html in any text editor, e.g. Notepad)
- Passcode: search for  var PASS = "000";  and change the digits.
  The keypad shows 3 dots. If you use a different number of digits, add or remove
  <span class="dot"></span> in the dots row so the dots match.
- Letter text: search for  Edit the letter here  and change the text in the <p> lines.
- Song: replace song.mp3 with another file of the same name. Starting volume: search for  var level = 0.6;
- Pictures: replace scrap.jpg (the "I love you" page, landscape) or letter-bg.jpg
  (the letter page, portrait) with your own image using the same file name.

NOTE
- The passcode is stored inside the page, so it keeps casual visitors out but is not real security.

EMAIL ALERT WHEN SOMEONE OPENS THE LINK (khsreehari9@gmail.com)
- Works once the site is on Netlify (drag this folder to https://app.netlify.com/drop).
- In Netlify: your site > Forms (or Project configuration > Notifications > Form submission notifications)
  > Add notification > Email notification > enter khsreehari9@gmail.com, form: "visit". Save.
- You get one email each time she reaches a step: 1 opened the link, 2 correct passcode,
  3 "I love you" page, 4 letter opened, 5 end of the letter.
- Opening index.html from your computer, or any preview inside Claude, sends nothing.
- Your own test visits on the live link will also send emails.
- Prefer Formspree? Create a form there with your Gmail, then paste its URL into  var NOTIFY_URL = "";
