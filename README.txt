AKS STUDIO — Photo Editor PWA
================================

Es folder mein aapki app hai:
  index.html      -> Asal app (photo editing yahan hoti hai)
  manifest.json   -> PWA install file
  sw.js           -> Offline kaam karne ke liye
  icon-192.png / icon-512.png -> App icon

--------------------------------
SEEDHA ISTEMAAL (Editing ke liye)
--------------------------------
"index.html" ko seedha double-click kar ke kisi bhi browser (Chrome/Safari)
mein khol lein. Gallery se Photo select karna, 110+ filters, Adjust sliders
(Brightness, Warmth, Vignette, Sharpen, Grain waghera), Crop/Rotate, Auto
Enhance aur Save/Download — sab kuch bina internet ke fori chal jayega.

--------------------------------
CAMERA aur "APP ki tarah Install" ke liye
--------------------------------
Mobile browsers security ki wajah se seedha file khol kar CAMERA access
NAHI detay. Camera aur "Add to Home Screen" (real PWA install) ke liye
in files ko kisi HTTPS jagah par host karna hoga. Aasan (bilkul FREE)
tareeqay:

1) Netlify Drop (sab se aasan, sign-up ki zaroorat nahi):
   https://app.netlify.com/drop
   -> Yeh poora folder (ya iski zip) wahan drag-drop karein.
   -> Turant ek https:// link mil jayega, wahi phone mein kholain.

2) GitHub Pages: folder ko GitHub repo mein daal kar Pages on kar dein.

3) Vercel / Firebase Hosting: bhi free hain, same tareeqa.

Jab bhi yeh https link phone ke Chrome/Safari mein khulay ga:
- Camera button se seedha photo khainch kar edit kar saken gay.
- Browser menu se "Add to Home Screen" kar ke isay app ki tarah
  install kar saken gay (bilkul native app jaisa icon aur experience).

--------------------------------
TIPS
--------------------------------
- Filters tab mein har filter ka live thumbnail preview milta hai —
  category ke naam (Vivid, Noir, Cinematic, Sunehri, waghera) ke
  neeche horizontally scroll karein.
- "Auto Enhance" button ek tap mein roshni/contrast/sharpness khud
  set kar deta hai — phir Adjust tab se aur nikhar sakte hain.
- Undo/Redo top bar mein maujood hain, aur "Compare" (beech wala
  gol icon) dabaye rakhne se original photo dikhti hai.
- Photo hamesha aapke phone/computer ke andar hi rehti hai — kahin
  upload nahi hoti, is liye poori privacy mehfooz hai.
