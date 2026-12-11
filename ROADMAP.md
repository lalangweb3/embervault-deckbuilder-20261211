# EMBERVAULT — roadmap (SOP game 6 tahap, ringkas)

## Bedah tema
Roguelike deckbuilder: run = panjat peta ruangan bercabang 3 act, tiap node
mengakhiri/mengubah run (battle/elite/rest/shop/event/boss act). Inti keputusan:
energi terbatas vs hand, intent musuh terbaca, reward kartu membentuk deck,
relic pasif mengubah aturan, HP/gold sumber daya antar-node. Kalah = run berakhir,
menang = boss act 3 tumbang. Semua nama/art/suara original prosedural.

## Matriks komponen → layar
| Komponen | Title | Combat | Map | Reward/End |
|---|---|---|---|---|
| Deck draw+count, discard, exhaust | – | kiri/kanan bawah besar | deck count di HUD | deck list upgrade |
| Hand kartu (cost orb, art, teks) | kartu melayang hidup | fan 5 kartu besar | – | 3 pilihan besar |
| Energy counter | – | orb besar 3/3 | – | – |
| Musuh + intent ikon+angka | siluet hidup | 1–2 musuh besar + intent pill | ikon node | boss besar |
| Peta ruangan bercabang | mini-map glow | tombol Map | SVG node+jalur+legend | jalur selesai |
| HP/block/status/relic/gold | – | HUD atas + pill status | HUD atas | ringkasan run |

## HUD & palet
Satu palet: arang #17110d, ember #ff7a2f, emas #ffc857, teal #2ec4b6, krem #f5e9d3.
UI besar kontras tinggi, tanpa teks kecil; kartu 148×208, intent pill 28px.
Live title: canvas bara + arches + kartu/musuh melayang di belakang judul.

## Sistem (angka nyata di kode)
42 kartu (attack/skill/power), 14 relic, 9 jenis musuh (+elite/boss),
3 act × peta 7 lantai + boss, 4 status (Vulnerable/Weak/Poison/Burn),
upgrade kartu, seed deterministik ?seed=, WebAudio sintetis + mute,
animasi kartu & damage number, intent attack/defend/buff/debuff.

## Tahap
1. Roadmap ini. 2. Game DOM+canvas vanilla, file statis, tanpa network.
3. main.ts deterministik + dossier. 4. Screenshot 1280×720 ×4 + QA visual.
5. Playtest headless + kit check. 6. Repo publik + About/topics. Tanpa submit/fee.
