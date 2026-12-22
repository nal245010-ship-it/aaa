# LAOBIZ AI HUB Pro — ພ້ອມອັບໂຫຼດຂຶ້ນ GitHub Pages

## ໂຄງສ້າງໄຟລ໌

- `index.html` — ແອັບຫຼັກ (ບໍ່ໄດ້ປ່ຽນໂຄ້ດເລີຍ ຍັງເຮັດວຽກຄືເກົ່າ ມີຄົບ 4 ພາສາ)
- `.nojekyll` — ບອກ GitHub Pages ໃຫ້ສົ່ງໄຟລ໌ກົງໆ ໂດຍບໍ່ຜ່ານ Jekyll
- `404.html` — ໜ້າແຈ້ງເຕືອນເມື່ອເປີດລິ້ງຜິດ
- `lo/`, `th/`, `en/`, `zh/` — ລິ້ງເຂົ້າແອັບແຍກຕາມພາສາ (`/lo/`, `/th/`, `/en/`, `/zh/`)
- `languages/` — ຂໍ້ຄວາມແຍກອອກຕາມແຕ່ລະພາສາ (535 ຂໍ້ ແຖວດຽວກັນກົງກັນທຸກພາສາ):
  - `lo.txt`, `th.txt`, `en.txt`, `zh.txt`
  - `translations.json` (ຄູ່ 4 ພາສາໃນໄຟລ໌ດຽວ ສຳລັບນຳໄປໃຊ້ຕໍ່)

## ວິທີແກ້ 404 ເມື່ອເປີດລິ້ງ GitHub Pages

404 ຕອນເປີດລິ້ງ ບໍ່ໄດ້ເກີດຈາກໂຄ້ດໃນ `index.html` ແຕ່ເກີດຈາກ GitHub Pages ຍັງຫາໜ້າ `index.html` ບໍ່ເຈິ. ໃຫ້ເຮັດຕາມຂັ້ນຕອນນີ້:

1. ສ້າງ Repository ໃໝ່ໃນ GitHub ແລະ **ຕັ້ງເປັນ Public** (ແພັກເກດຟຣີຕ້ອງ Public ຈຶ່ງເປີດເວັບໄດ້).
2. ອັບໂຫຼດ **ໄຟລ໌ ແລະ ໂຟນເດີທັງໝົດໃນໂຟນເດີນີ້** ໄປໄວ້ທີ່ **root** ຂອງ repo
   (ຕ້ອງເຫັນ `index.html` ຢູ່ແຖວທຳອິດສຸດ ຢ່າວາງໄວ້ໃນໂຟນເດີຍ່ອຍເຊັ່ນ `LAOBIZ/index.html`).
3. ໄປທີ່ **Settings → Pages** → ພາກ **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** (ຫຼື branch ທີ່ເຈົ້າອັບໄຟລ໌ຂຶ້ນໄປ ເຊັ່ນ `master`)
   - Folder: **/(root)**
   - ກົດ **Save**
4. ລໍປະມານ 1–2 ນາທີ ແລ້ວເປີດ:
   `https://<ຊື່ຜູ້ໃຊ້ GitHub>.github.io/<ຊື່ repo>/`
   (ຢ່າໃຊ້ລິ້ງ `github.com/.../blob/...` ເພາະນັ້ນແມ່ນໜ້າເບິ່ງໄຟລ໌ ບໍ່ແມ່ນເວັບ).
5. ຖ້າຍັງ 404 ໃຫ້ກວດ 4 ຢ່າງນີ້:
   - repo ເປັນ **Public** ຫຼືຍັງ
   - ຊື່ໄຟລ໌ຕ້ອງເປັນ `index.html` **ຕົວນ້ອຍທັງໝົດ** (ບໍ່ແມ່ນ `Index.html`)
   - branch ໃນ Settings → Pages ຕົງກັບ branch ທີ່ມີໄຟລ໌ຈິງ
   - Folder ຕ້ອງເລືອກ `/(root)` (ບໍ່ແມ່ນ `/docs`) ຫຼື ຖ້າເລືອກ `/docs` ຕ້ອງຍ້າຍໄຟລ໌ທັງໝົດໄປໃສ່ໂຟນເດີ `docs/`

### ລິ້ງແຍກພາສາ (ຫຼັງເປີດ Pages ສຳເລັດ)

- `https://<ຊື່ຜູ້ໃຊ້>.github.io/<repo>/lo/` — ລາວ
- `https://<ຊື່ຜູ້ໃຊ້>.github.io/<repo>/th/` — ไทย
- `https://<ຊື່ຜູ້ໃຊ້>.github.io/<repo>/en/` — English
- `https://<ຊື່ຜູ້ໃຊ້>.github.io/<repo>/zh/` — 简体中文
- `https://<ຊື່ຜູ້ໃຊ້>.github.io/<repo>/` — ເລືອກພາສາໄດ້ໃນແອັບ

### ໝາຍເຫດກ່ຽວກັບຟັງຊັນ AI / OCR

GitHub Pages ເປັນບ່ອນໂຮດໄຟລ໌ຄົງທີ່ (static) ບໍ່ມີ Server ສຳລັບ `/api/...` ດັ່ງນັ້ນປຸ່ມ AI Copilot ແລະ OCR ທີ່ຕ້ອງເຊື່ອມ Backend ຈະຂຶ້ນ 404 ເມື່ອໃຊ້ງານ ສ່ວນຂາຍໜ້າຮ້ານ / ສາງ / ການເງິນ / ວິເຄາະທັງໝົດໃຊ້ໄດ້ປົກກະຕິໂດຍບໍ່ຕ້ອງມີ Server.
