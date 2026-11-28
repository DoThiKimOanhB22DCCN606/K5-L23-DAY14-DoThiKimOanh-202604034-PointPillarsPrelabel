# Bao cao Day 14 - Do Thi Kim Oanh - 202604034

- MSSV: `202604034`
- Ho ten: `Do Thi Kim Oanh`
- SEED cua buoi lab: `D14-CEA1144A4E81`
- `seed_tag` trong `frames_A.txt` va `frames_B.txt`: `82ac3100fd`

## 1. Du doan truoc sweep (buoc 5b)

Ghi truoc khi chay `scripts/pp_sweep.py`, rut gon ngay sau khi da co nhan tham chieu tap A.

- Tham so du kien giam cong sua nhieu nhat: `score_thr`
- Ly do: anh BEV tap A co nhieu cum xe gan nhau va mot so box du doan yeu xuat hien quanh vat the that. Tang nguong tin cay vua phai co the loai bot box thua ma van giu duoc cac xe co du diem LiDAR.
- Du doan cu the: thu nghiem `score_thr=0.2` den `0.4`; cac nguong 0.4-0.5 co the qua chat va lam tang box bi sot.

## 2. Tap A: sua tay va tune

Bo `pred_A.json` baseline co 100 box tren 3 frame:

| Frame | So box baseline |
|---|---:|
| `s03f34` | 42 |
| `s04f47` | 21 |
| `s05f48` | 37 |

Sau khi thu cong sua nhan tap A, tong `ref_A.json` co 61 box. Ket qua baseline la 48 box xoa, 9 box them va 6 box sua, voi chi phi 26.4.

| Cau hinh | Xoa | Them | Sua | Chi phi |
|---|---:|---:|---:|---:|
| Goc (`0.1`, `0`) | 48 | 9 | 6 | 26.4 |
| `best_config.json` (`0.3`, `0`) | 5 | 9 | 6 | 13.5 |

- Tham so thay doi trong `best_config.json`: `score_thr` tang tu 0.1 len 0.3; `min_points` giu o 0.
- Ket qua leave-one-out: bo tung frame va chon cau hinh tren hai frame con lai:
  - Bo `s03f34`: chon `score_thr=0.3, min_points=0`, chi phi 4.6
  - Bo `s04f47`: chon `score_thr=0.3, min_points=0`, chi phi 4.3
  - Bo `s05f48`: chon `score_thr=0.3, min_points=0`, chi phi 4.6
- Cau hinh 0.3/0 on dinh tren ca ba fold va khong co fold nao chon nguong khac.

## 3. Truoc/sau (buoc 8)

Anh so sanh duoc luu tai `d14_034/compare/`.

![so sanh](../../d14_034/compare/s03f34.jpg)

- `scripts/pp_compare.py` ghi nhan giam 49% cong sua tren tap A: tong chi phi giam tu 26.4 xuong 13.5.
- So sanh tung frame: `s03f34` giam tu 10.0 xuong 4.6; `s04f47` giam tu 7.0 xuong 4.3; `s05f48` giam tu 9.4 xuong 4.6.
- Du doan truoc sweep la dung huong: nguong cao hon giup loai mot so box thua. Tuy nhien nguong 0.4 va 0.5 trong sweep lam tang them box bi sot; dieu nay cho thay cac nguong qua cao co the lam giam kha nang phat hien.
- Cau hinh 0.3/0 la diem can bang tot nhat giua viec giam box thua va tranh ghep qua nhieu box moi.

## 4. Tap B

Tap B gom 12 frame sau khi ma hoa theo SEED:

`s01f02`, `s01f27`, `s01f42`, `s02f04`, `s02f20`, `s02f40`, `s03f08`, `s03f25`, `s03f49`, `s04f06`, `s04f38`, `s04f58`

Tap B gom 297 box du doan sau khi dung cau hinh da tune va 206 box tham chieu sau sua tay.

| Xoa | Them | Sua | Chi phi |
|---:|---:|---:|---:|
| 103 | 12 | 0 | 42.9 |

- Loai vat ton cong sua nhieu nhat: box Car va Cyclist bi thua hoac can dong nhat lai do nhieu cum vat the trong cac frame tap B.
- Mot so box du doan o tap B da duoc giu nguyen vi trung voi tham chieu ve tam va kich thuoc trong nguong cho phep.
- Kich thuoc va yaw cua cac box da qua 50 m chi co anh huong han che den so lieu vi bai lab chi cham cac vat the trong ban kinh 50 m.

## 5. Gioi han

- Frame tap A va tap B co duoc tu Data-VF bang SEED cua buoi lab va ID hoc vien 034.
- Sweep va predictions duoc sinh truc tiep bang model PointPillars pinned va CPU fallback cua repo.
- Chi phi su dung dung cong thuc cua lab: `0.3*xoa + 1.0*them + 0.5*sua`.
- Sweep chi tune tren 3 frame cua tap A nen co kha nang overfit.
- PointPillars duoc huan luyen tren KITTI va chua co lop Truck/Bus goc; phan loai Truck/Bus tren VF can duoc xu ly va kiem tra bo sung.
