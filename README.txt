சேதுராமன் எண் கணிதம் – நிறுவக்கூடிய ஆப் (PWA)
=============================================

இந்த ZIP-இல் உள்ளவை
  index.html            ஆப் (முழுவதும்)
  manifest.webmanifest  ஆப் பெயர், ஐகான், நிறம்
  sw.js                 இணையம் இல்லாமலும் வேலை செய்ய
  icons/                ஆப் ஐகான்கள்

ஒரு முறை மட்டும்: இலவசமாக இணையத்தில் வைப்பது (GitHub Pages)
  1. github.com-இல் இலவசக் கணக்கு தொடங்கவும்.
  2. "New repository" → பெயர்: numerology → "Public" → Create.
  3. "uploading an existing file" → இந்த ZIP-ஐப் பிரித்த பின் உள்ள எல்லாக்
     கோப்புகளையும், icons கோப்புறையுடன் சேர்த்து இழுத்து விடவும் → "Commit changes".
  4. Settings → Pages → Branch: main, folder: / (root) → Save.
  5. 1–2 நிமிடம் கழித்து முகவரி வரும்:
     https://<உங்கள்-பெயர்>.github.io/numerology/

போனில் நிறுவுவது
  Android (Chrome): முகவரியைத் திறக்கவும் → "Install app" அல்லது ⋮ → "Install app".
  iPhone (Safari): முகவரியைத் திறக்கவும் → Share → "Add to Home Screen".
  ஒருமுறை திறந்த பின் இணையம் இல்லாமலும் வேலை செய்யும்.

மாற்றங்கள் செய்த பின்
  புதிய index.html-ஐ மீண்டும் upload செய்யவும். sw.js-இல் உள்ள
  VERSION = 'numerology-v1' என்பதை 'numerology-v2' என மாற்றி அதையும் upload செய்யவும்.
  அப்போதுதான் போன்களில் புதிய பதிப்பு வரும்.

குறிப்பு
  GitHub Pages "Public" ஆக இருப்பதால் முகவரிி தெரிந்த எவரும் திறக்கலாம்.
  இந்த ஆப்பில் பண்டிட் சேதுராமன் நூலின் வாசகங்கள் உள்ளன; பொதுவில் பகிர
  வேண்டுமானால் வெளியீட்டாளரிடம் (Meenakshi Family Trust) அனுமதி பெறவும்.

----------------------------------------------------------------------
English summary
  1. Create a free GitHub account, make a public repository "numerology".
  2. Upload all files from this ZIP (keep the icons folder) and commit.
  3. Settings → Pages → Branch main, / (root) → Save.
  4. Open https://<your-username>.github.io/numerology/ on your phone:
     Android Chrome → Install app; iPhone Safari → Share → Add to Home Screen.
  5. After editing, re-upload index.html and bump VERSION in sw.js.
  Any static host works too (Netlify Drop, Cloudflare Pages) — it must be https.
