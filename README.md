# CyberTopup LAO (PWA Version)

ລະບົບເວັບໄຊ້ເຕີມເກມ, ຂາຍແອັບພຣີມ້ຽມ (ຕັດສະຕ໋ອກອັດຕະໂນມັດ), ລະບົບຕົວແທນຈຳໜ່າຍ (VIP Agent) ແລະ ໜ້າຈັດການຫຼັງບ້ານ (Admin Panel) ຮອງຮັບການຕິດຕັ້ງເປັນແອັບ **PWA (Progressive Web App)** ແລະ ອັບໂຫຼດຂຶ້ນ **GitHub Pages** ໄດ້ທັນທີ.

## ໂຄງສ້າງໄຟລ໌
- `index.html` — ໜ້າເວັບຫຼັກ ແລະ ລະບົບການເຮັດວຽກທັງໝົດ (Customer / Agent / Admin)
- `manifest.json` — ໄຟລ໌ຕັ້ງຄ່າ PWA (ຊື່ແອັບ, ໄອຄອນ, ໂໝດເຕັມຈໍ Standalone)
- `sw.js` — Service Worker ສຳລັບເຮັດ Offline Cache ແລະ ຮອງຮັບການກົດ Install App
- `icon.svg` — ໂລໂກ້ແອັບຄວາມລະອຽດສູງ

## ວິທີເອົາຂຶ້ນ GitHub Pages (ຟຣີ 100%)
1. ສ້າງ Repository ໃໝ່ໃນ GitHub (ເຊັ່ນ `cybertopup-lao`) ແບບ **Public**
2. ອັບໂຫຼດທັງ 4 ໄຟລ໌ (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) ເຂົ້າໄປໃນ Repository
3. ໄປທີ່ເມນູ **Settings** > **Pages**
4. ຢູ່ຫົວຂໍ້ **Branch** ໃຫ້ເລືອກ `main` ແລະ ໂຟນເດີ `/ (root)` ແລ້ວກົດ **Save**
5. ລໍຖ້າປະມານ 1 ນາທີ ຈະໄດ້ລິ້ງເວັບໄຊ້ (HTTPS) ທີ່ສາມາດກົດ **"Add to Home Screen / ຕິດຕັ້ງແອັບ"** ເທິງມືຖື iOS ແລະ Android ໄດ້ທັນທີ!
