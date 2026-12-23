# South Sudan — OpenStreetMap places and cities

The named places and the cities of **South Sudan** (SS), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 10,466 places in 1 part(s) of this repository
- 2,295 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 1,098 transport stops and 0 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **22 cities**, **185 towns** and 2,088 smaller settlements, 2,295 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Aweil | city | 8.7693 | 27.3962 |
| Bor | city | 6.2109 | 31.5614 |
| Bëntiw | city | 9.2481 | 29.7977 |
| CITY OF KAJO KEJI | city | 3.8350 | 31.5768 |
| Dik Mareeng | city | 6.9882 | 32.5159 |
| Juba | city | 4.8459 | 31.5959 |
| Kuajok | city | 8.3024 | 27.9789 |
| Kuanylualthɔ̱än | city | 8.6147 | 33.0581 |
| köbɛ | city | 7.7929 | 33.0029 |
| Lɛ̈r | city | 8.3041 | 30.1411 |
| Malakal | city | 9.5389 | 31.6584 |
| Mayom | city | 9.2257 | 29.1662 |
| Nimule | city | 3.5969 | 32.0601 |
| Pibor | city | 6.8011 | 33.1297 |
| Renk | city | 11.7519 | 32.8088 |
| Rumbek | city | 6.8064 | 29.6767 |
| Torit | city | 4.4135 | 32.5682 |
| Wau | city | 7.7001 | 27.9909 |
| Wa̱a̱t | city | 8.1794 | 32.1529 |
| Yambio | city | 4.5681 | 28.3977 |
| Yei | city | 4.0942 | 30.6757 |
| Yi̱o̱d | city | 8.1236 | 31.4098 |
| Abiemnhom | town | 9.3957 | 28.8210 |
| Abukadara | town | 11.8320 | 32.7979 |
| Adong | town | 9.2463 | 32.1537 |
| Aduel | town | 6.6269 | 29.8976 |
| Akak | town | 9.0681 | 28.1158 |
| Akuem | town | 8.9533 | 27.5065 |
| Al Fifi | town | 10.0374 | 25.0241 |
| Alek | town | 8.6701 | 28.1489 |
| Aneet/Agok Anyiel Kuac Boma Turalei Payam - Twic County | town | 9.3494 | 28.5805 |
| Ariath | town | 9.1038 | 27.2294 |
| Aroyo | town | 8.6685 | 26.8536 |
| Atar | town | 9.3375 | 31.4079 |
| Bagari | town | 7.5739 | 27.8902 |
| Baliet | town | 9.2972 | 32.0662 |
| Ban Jallo | town | 10.1217 | 32.8770 |
| Bauw | town | 8.8414 | 29.7280 |
| Bazi | town | 3.5993 | 30.8076 |
| Bereka | town | 4.4011 | 31.0409 |
| Betalado | town | 4.1419 | 33.5830 |
| Bienythiang | town | 9.8307 | 32.0401 |
| Bira | town | 3.8341 | 33.5874 |
| Bisellia | town | 7.7590 | 27.6964 |
| Boma | town | 6.1825 | 34.3922 |
| Boro Medina | town | 8.4628 | 24.8123 |
| Bunj | town | 9.9634 | 33.7259 |
| Bwong | town | 9.1131 | 32.2057 |
| Canal | town | 9.3650 | 31.5485 |
| Chahari | town | 4.2886 | 33.1433 |
| Chahari | town | 4.2915 | 33.1453 |
| Chorokol | town | 4.2276 | 33.1910 |
| Cueibet | town | 7.0147 | 29.2470 |
| Cuhudum | town | 4.2331 | 33.4945 |
| Dhor-Nhom | town | 7.4144 | 30.4646 |
| dhuɔrɛdiŋ | town | 8.6028 | 32.9999 |
| Diŋkar | town | 8.7853 | 33.0406 |
| Dok | town | 8.1909 | 30.3061 |
| Doruma | town | 4.7175 | 27.6810 |
| Duk Padiet | town | 7.7498 | 31.3960 |
| Duk Payuel | town | 7.4830 | 31.5171 |
| Dɔmɛ | town | 8.8827 | 32.5722 |
| El Aburu | town | 9.8505 | 24.8864 |
| El Seriha | town | 11.9457 | 32.1063 |
| Ezo | town | 5.0857 | 27.4667 |
| Galthok | town | 5.8808 | 31.5731 |
| Ganyiel | town | 7.4035 | 30.4732 |
| Geigar | town | 11.9933 | 32.7614 |
| Girbanat | town | 12.0400 | 33.0324 |
| Gogrial | town | 8.5344 | 28.0985 |
| Gok Machar | town | 9.2158 | 26.8612 |
| Gui̱t | town | 9.1626 | 29.9140 |
| Gumuruk | town | 6.6351 | 32.9095 |
| Hilal | town | 4.5170 | 33.3230 |
| Hiyala | town | 4.4614 | 32.8720 |
| Hyala | town | 4.4618 | 32.8715 |
| Ibba | town | 4.7914 | 29.1365 |
| Ikwoto | town | 4.0785 | 33.1079 |
| Itingi | town | 4.1456 | 33.6841 |
| Jalhak | town | 11.0479 | 32.6973 |
| jamam town | town | 10.1451 | 33.2240 |
| Jambo | town | 5.0656 | 30.7342 |
| Jau | town | 10.2738 | 29.9855 |
| Kajo Keji | town | 3.8733 | 31.6650 |
| Kaka | town | 10.5795 | 32.1509 |
| Kapoeta | town | 4.7691 | 33.5900 |
| Kassangor | town | 5.7671 | 33.9730 |
| Kaya | town | 3.5470 | 30.8811 |
| Kediba | town | 5.5148 | 30.7210 |
| KHikilai | town | 4.1336 | 33.6015 |
| KHiman | town | 4.0866 | 33.8739 |
| Kiech Kon | town | 8.9528 | 32.9282 |
| Kimotong | town | 4.7156 | 33.2480 |
| Knich | town | 8.8423 | 27.4310 |
| Kodok | town | 9.8875 | 32.1083 |
| Ko̱c | town | 8.5931 | 29.9955 |
| Kuajiena | town | 7.5098 | 28.2740 |
| Labone | town | 3.7994 | 32.7546 |
| Lafon | town | 5.0290 | 32.4731 |
| Lainya | town | 4.3397 | 31.0755 |
| Lankien | town | 8.5249 | 32.0619 |
| Liet-Nhom | town | 8.6046 | 28.4783 |
| Likuangole | town | 7.0507 | 33.0076 |
| Lobira | town | 4.4158 | 33.0591 |
| Lorema | town | 4.1606 | 33.6598 |
| Lotome | town | 3.9750 | 33.4491 |
| Lounyaker | town | 8.2326 | 28.3876 |
| Lui | town | 5.3385 | 30.4483 |
| Mabior | town | 7.1654 | 31.4038 |
| Mabior | town | 9.2440 | 27.5104 |
| Madiŋ | town | 8.7729 | 33.3217 |
| Magwi | town | 4.1279 | 32.2996 |
| Maiwut | town | 8.6107 | 33.9239 |
| Malek Alel | town | 8.5944 | 27.5963 |
| Malualkon | town | 9.0186 | 27.6256 |
| Mandɛ̈ŋ | town | 8.5329 | 33.1194 |
| Mankien | town | 9.0524 | 29.0942 |
| Mapel | town | 7.2924 | 28.4405 |
| Maper | town | 7.7007 | 29.7205 |
| Marial Baai | town | 9.1028 | 26.8503 |
| Maridi | town | 4.9144 | 29.4645 |
| Mathiaŋ | town | 9.0261 | 33.4971 |
| Mayiandi̱t | town | 8.1344 | 30.0050 |
| Melut | town | 10.4420 | 32.2025 |
| Minkamman | town | 6.0548 | 31.5148 |
| Mir Mir | town | 8.4663 | 30.0999 |
| Mir Mir | town | 8.4694 | 30.1009 |
| Mogiri | town | 4.8910 | 31.8499 |
| Moli | town | 4.0290 | 31.9544 |
| Mongalla | town | 5.1999 | 31.7699 |
| Morobo | town | 3.6866 | 30.7762 |
| Motot | town | 8.1647 | 32.0489 |
| Moyo | town | 3.6538 | 31.7245 |
| Mulbok | town | 11.1534 | 32.6809 |
| Mundri | town | 5.3484 | 30.3227 |
| Mvolo | town | 6.0608 | 29.9568 |
| Nadupongor | town | 4.1018 | 33.7281 |
| Nagero | town | 6.3940 | 27.7697 |
| Narus | town | 4.5048 | 34.1660 |
| New Fangak | town | 9.4073 | 31.1622 |
| New Palouch | town | 10.4242 | 32.5774 |
| Ngauro | town | 4.4545 | 33.6846 |
| Nhialdiu | town | 9.0230 | 29.6762 |
| Nimni | town | 9.3066 | 30.0297 |
| Nyal | town | 7.7287 | 30.2467 |
| Nyamlell | town | 9.1276 | 26.9899 |
| Nyang | town | 6.7103 | 30.6025 |
| Nyin Akok | town | 7.9226 | 28.0301 |
| Nzara | town | 4.6413 | 28.2474 |
| Old Fangak | town | 9.0669 | 30.8800 |
| Owiny Kibul | town | 3.8417 | 32.2667 |
| Padak | town | 6.4311 | 31.5536 |
| Paguir | town | 9.1167 | 30.7670 |
| Pajok | town | 3.8650 | 32.4819 |
| Pajut | town | 7.7480 | 31.6920 |
| Paloich | town | 10.4583 | 32.5466 |
| Panipandiar | town | 6.0238 | 31.6250 |
| Pariak | town | 5.9717 | 31.6611 |
| Pariang | town | 9.9190 | 29.9817 |
| Pieri | town | 8.0418 | 32.0298 |
| Piobokoi | town | 4.0816 | 33.7585 |
| Pochalla | town | 7.1836 | 34.0956 |
| Poktap | town | 7.4567 | 31.4117 |
| Pulturuk | town | 8.5937 | 31.9498 |
| Radoum | town | 9.8253 | 24.8469 |
| Raja | town | 8.4695 | 25.6794 |
| Riang Aketh | town | 8.8566 | 27.5614 |
| Rier Market | town | 8.7839 | 30.0999 |
| Riwoto | town | 4.8803 | 33.5079 |
| Rokon | town | 5.1319 | 30.9416 |
| Ruath-Nyibol | town | 9.0334 | 28.9349 |
| Rubkona Market | town | 9.2894 | 29.7895 |
| Rupkuai | town | 8.3902 | 30.0804 |
| Songo | town | 9.8026 | 24.3488 |
| Tali | town | 5.9002 | 30.7745 |
| Tambura | town | 5.6096 | 27.4684 |
| Terekeka | town | 5.4505 | 31.7540 |
| Thiet | town | 7.6082 | 28.8102 |
| Tindalo | town | 5.6608 | 31.0637 |
| Tonga | town | 9.4726 | 31.0457 |
| Tonj | town | 7.2752 | 28.6819 |
| Torakit | town | 11.0012 | 32.6412 |
| Tore | town | 4.5045 | 30.1550 |
| Turalei | town | 9.0934 | 28.4303 |
| Turaybah | town | 11.1787 | 32.6756 |
| Ulaŋ | town | 8.6560 | 32.7186 |
| Wadakona | town | 11.6112 | 32.7238 |
| Walgak | town | 8.1595 | 32.2398 |
| Wanyjok | town | 9.0130 | 27.5719 |
| Warawar | town | 9.1437 | 27.6129 |
| Warrap | town | 8.0900 | 28.6365 |
| Wau | town | 9.6610 | 31.7450 |
| Waŋkɛy | town | 9.0882 | 29.4528 |
| Werngueny | town | 6.3401 | 31.6560 |
| Wernyol | town | 7.3324 | 31.4135 |
| Wonduruba | town | 4.5488 | 31.0016 |
| Wulu | town | 6.5115 | 29.6278 |
| Yida | town | 10.1027 | 30.0929 |
| Yirol | town | 6.5566 | 30.5022 |
| Yuai | town | 7.9071 | 31.8880 |
| أبيي | town | 9.5964 | 28.4403 |
| أم حجار | town | 9.4940 | 24.5210 |
| الروتروتايا | town | 9.8280 | 24.5590 |
| المقينص | town | 11.9482 | 32.1068 |
| حفرة النحاس | town | 9.5678 | 24.2322 |
| كافيا كنجي | town | 9.2730 | 24.4167 |
| منجم أغبش | town | 9.3800 | 24.0967 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
