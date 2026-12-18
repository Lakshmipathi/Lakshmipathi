### Hi, I'm Lakshmipathi

Linux engineer. 21 years of open source — from kernel modules to web platforms to Android apps. Creator and Co-founder www.webminal.org

I build tools across **filesystems, infrastructure, and developer platforms**.

#### Awards & press

- [**FOSS India Awards**](http://www.giis.co.in/LFY.png) winner (giis)
- Featured in **Linux For You** (India), [**Linux Format**](http://www.giis.co.in/giis_LXF.jpg) (UK), [**CT Magazine**](https://giis.co.in/ct_pg1_Jan_2014.jpg) (Germany), [**Genbeta**](https://bit.ly/37S64BH) (Spain)
- Speaker at
  [**FOSSUnited**](https://www.youtube.com/live/7ChxYYjlvpc?t=8610)
  [**OpenSourceIndia**](https://www.opensourceindia.in/osi-speakers-2026/lakshmipathi-ganapathi/)
  [**FOSSASIA**](https://www.youtube.com/watch?v=pTxi-APR3J4)

#### Filesystem tools

- **[dduper](https://github.com/Lakshmipathi/dduper)** — Fastest way to deduplicate files on BTRFS. Uses filesystem checksums instead of userspace hashing. Written in Rust and Python.
- **[giis](https://github.com/Lakshmipathi/giis)** — Undelete files from ext3 filesystems. Won [FOSS India Awards](http://www.giis.co.in/LFY.png).
- **[giis-ext4](https://github.com/Lakshmipathi/giis-ext4)** — ext4 file recovery using ext2lib and sqlite3 for inode tracking. [Demo](http://giis.co.in/giis-ext4_recovery.ogv).
- **[extcarve](https://github.com/Lakshmipathi/extcarve)** — Forensic file carving tool. Recovers files using magic byte signatures from damaged filesystems.
- **[ChainsawFS](https://github.com/Lakshmipathi/chainsawfs)** — Linux kernel module that auto-deletes oldest files when disk is full. Custom ext2 filesystem. [Demo](http://giis.co.in/chainsaw.ogv).
- **[expirer](https://github.com/Lakshmipathi/expirer)** — Set expiry dates on files. They get auto-deleted when the time comes.
- **[minili](https://github.com/Lakshmipathi/minili)** — Entire Linux distro in 3.8MB. Built from scratch using Linux From Scratch. [Download ISO](http://giis.co.in/minili.iso).

#### BTRFS kernel work

- **dump-csum** — Patch to btrfs-progs exposing filesystem checksums to userspace. [First posted in 2015](https://stackoverflow.com/a/34163236/246365), powers dduper.
- **btrfs-progs** — Contributed [patches](https://patchwork.kernel.org/project/linux-btrfs/list/?submitter=144071) to BTRFS tools and xfstests.
- **[BTRFS-CI](https://gitlab.com/giis/btrfs-progs/pipelines)** — Built GitLab CI pipeline for kernel image creation and automated testing with QEMU.
- **[Scrub test cases](https://btrfs.wiki.kernel.org/index.php/Scrub_corruption_cases)** — Developed corruption test scenarios for BTRFS scrub verification.

#### Web & infrastructure

- **[webminal.org](https://www.webminal.org)** — Learn Linux in your browser. Full platform with Flask backend, Docker/LXC containers, multiple editors, and eBPF monitoring. Running for 15 years. [IDE demo](https://www.youtube.com/watch?v=GW72o6E6Lbg).
- **[DistroQA](https://gitlab.com/giis/distroQA)** — Automated Linux ISO testing using containers. [FOSSASIA talk](https://www.youtube.com/watch?v=pTxi-APR3J4).

#### Android apps

- **Parted4Android** — Ported GNU parted to Android with custom UI for partition management. [Demo](https://www.youtube.com/watch?v=PtHSiNQ-9z4).
- **SpaceMachine** — Use SD card as internal storage on Android. [Demo](https://www.youtube.com/watch?v=Ze9CnCwrfbA).
- **Link2Cloud** — Run apps directly from cloud storage via sshfs. [Demo](https://www.youtube.com/watch?v=KpmVVDBpsCE).
- **[Optimising App Fixer](https://play.google.com/store/apps/details?id=in.co.giis.optimisingappfixer)** — Fixed the infamous "Optimising App" boot loop by debugging Zygote process.

## 📱 My Android apps on Google Play

**639 user reviews** across **7 apps** · **27 languages** · **476 different device models** · 2016–2020
### ⭐ Five-star comments

<details>
<summary><b>Show all 134 five-star comments</b> (click to expand)</summary>

🌟 = comments that made me smile :-)

<details>
<summary>Optimizing Apps fix (88)</summary>

- 🌟 <b>"Holy. ****. This app actually worked on the first attempt. To say that i was surprised is an understatement. The "App optimization x of xx" problem is pervasive and solutions range from intermediate to advanced (samsung firmware flash anyone?). This app bypassed those potential solutions and solved the problem immediately. Well done app developers. I'm going to donate precisely because you made this free. Thank you for that as many can not afford to do so."</b> <sub>(2020-09-03, en, Presto)</sub>
- 🌟 <b>"thnxxx brooo i want to give you 10starss ...... thnxxx brooo..."</b> <sub>(2019-05-16, en, ELUGA_I2)</sub>
- 🌟 <b>"This is the only REAL answer to the problem i could find on the whole internet. Many people give many advices, like: -rebooting with or without the recharging cable connected -rebooting with or without the SD card in its slot -many many more else. Almost everybody advices to do a factory reset if all of their methods have proven uneffective. They just don't work, because they don't address the problem. Moreover, a factory reset wouldn't work for me for just one simple reason: i have no app installed on my phone. The apps involved are ALL system apps. That means that a factory reset would not solve the problem, or at least it would just temporarily. Thank you so much, such a comprehension of how things work, and such a capacity of creating a solution so easy for the everyday user. Thanks to you so my reboot now only lasts less than 1 min, before it was more than 20 minutes. 5 stars are just not enough."</b> <sub>(2019-02-06, it)</sub>
- 🌟 <b>"it's make me happy it's saved my time.. it really deserve 5 star 🌟"</b> <sub>(2019-01-19, en, WBW5615WA)</sub>
- 🌟 <b>"Well God damn it this app actually worked on my Nexus 4 rooted with stock rom and twrp, I'm staggered lol. Ever since rooting it with SU it's been doing the optimizing apps and taking 20 mins to start, downloaded this, hit fix it and Wham, starts straight away, much thanks. Would you mind telling me exactly how the bug comes about? i remember it happening on an old moto x as well but i just booted into safe mode i think, and before updating any apps etc i have to unfix yes? Nice job and thanks"</b> <sub>(2018-12-26, en, mako)</sub>
- 🌟 <b>"It's like magic..it fix my problem..before these, i have reset my phone and my data lose and reinstall app..thanks to developer..u are hero!"</b> <sub>(2018-07-19, en, S2)</sub>
- 🌟 <b>"Edit: Developer replied back within 12 hours. My tab is up now thanks to guys in the comments for detailing the problem. Thanks also to the developer!!"</b> <sub>(2018-03-15, en, mido)</sub>
- 🌟 <b>"Life Saver!"</b> <sub>(2017-10-31, pt, MS50)</sub>
- 🌟 <b>"I love this app..!!!!"</b> <sub>(2017-10-17, en, MyPhone_MY28S)</sub>
- 🌟 <b>"Brilliant ! One click fix instead of waiting for 114 apps to optimize on every boot. Saved me a lot of hassle."</b> <sub>(2017-09-25, en, flo)</sub>
- 🌟 <b>"Saved my phone!"</b> <sub>(2017-09-20, it, mako)</sub>
- 🌟 <b>"Wow thanks mate you save me from factory reseting my phone 👏 u are the real mvp"</b> <sub>(2017-06-30, en, MyPhone_MY33)</sub>
- 🌟 <b>"A life saver 😍, thanks for this app and your great support"</b> <sub>(2017-06-14, en, C6603)</sub>
- 🌟 <b>"Thanks so much for creating such an amazing app. I love it😘😘"</b> <sub>(2017-06-05, en, cygni)</sub>
- 🌟 <b>"Amazingly worked Nexus 10! Thanks! I think it even reduced boot time by 50%!!! (Edit: Fortunately, it also works even when you update apps without "unfixing" it.)"</b> <sub>(2017-06-03, en, A0001)</sub>
- "Funcionou, thank you!" <sub>(2021-08-13, pt, condor_udstv)</sub>
- "Ok" <sub>(2021-01-11, id, S50G)</sub>
- "It work, but i forgot to unlock before install xposed so all app crash after reboot. I have to reset device :))" <sub>(2020-11-18, en, ASUS_X013D_2)</sub>
- "Good" <sub>(2020-08-17, en, S1a40)</sub>
- "It is very good aps, for root mobile." <sub>(2020-07-06, en, P6)</sub>
- "nc app" <sub>(2020-06-27, en, P6)</sub>
- "Fix didn't work first time around so I almost gave up on it. Worked as expected and gave the successful message, but the optimizing screen kept popping up at boot. Wasn't until I tried it again a few days (or perhaps several device reboots) later that it worked. Didn't actually skip the optimizing screen, but cut down the load time from 15 minutes to some 30 secs. I found eventually that a solution to the optimizing loop was to simply switch from SuperSU to Magisk. This might help someone else." <sub>(2020-06-19, en, TECNO-L8)</sub>
- "Very nice app ,it's fixed optimising 1app1 , thanks" <sub>(2020-05-25, en, PB2-670M)</sub>
- "Nice" <sub>(2020-03-25, id, grandpplte)</sub>
- "Awesome" <sub>(2020-03-16, en, Primo_NX4_mini)</sub>
- "Its worked on my redmi note 2 using rom cwm12.1 lolipop, but guys you have need rooted your device first" <sub>(2020-03-09, vi, hermes)</sub>
- "Ok" <sub>(2020-02-17, vi, htc_alpine_dugl)</sub>
- "Bom" <sub>(2019-11-02, pt, manta)</sub>
- "Λειτουργεί στο δικό μου. Δεν καθυστερεί στην εκκίνηση για optimization των εφαρμογών" <sub>(2019-09-08, el, P182A20)</sub>
- "Great app worked for me" <sub>(2019-08-19, fr, itel_it1408C)</sub>
- "Perfect App For Root Mobile No Optimize Option After Fix With This App" <sub>(2019-05-18, en, P70-A)</sub>
- "This works, although not everytime but it works! Thanks ☺" <sub>(2019-04-09, en, TECNO-J5)</sub>
- "This worked! It ended the never ending apps optimization on boot. Install, press "fix it" button, good to go, you can boot without the dreaded optimizing apps at boot. After you install or update any app, go back into the fix it app and press the "unfix it" button, then reboot so it can re-optimize the apps on your system again. After bootup, start the fix it app again and press the "fix it" button. Good to go. Like the instructions say, if you decide to uninstall the fix it app, unfix it first!" <sub>(2019-02-16, en, SSB-508D)</sub>
- "Work on my Asus ZenFone X013D" <sub>(2019-02-12, pt, err_value)</sub>
- "ok" <sub>(2019-01-12, vi, zerofltechn)</sub>
- "Very useful" <sub>(2018-12-11, en, hwt17)</sub>
- "Nice" <sub>(2018-12-08, vi, ASUS_Z00VD)</sub>
- "it work for me sir Thank you For this app it solve My problem" <sub>(2018-08-28, en, Flare_J1_mini)</sub>
- "amazing it work on my huawei y6 :))" <sub>(2018-08-25, en, HWTIT-U6582)</sub>
- "Wow it really works am impressed! Thanks a lot" <sub>(2018-08-11, pt, ASUS_Z00VD)</sub>
- "Resolveu o meu problemas quando ligo meu android. Precisa de root. Solve my when i power on my Android, need root. (Moto x 1 generation)" <sub>(2018-07-27, pt, ghost)</sub>
- "works for android one" <sub>(2018-07-16, en, A10_sprout)</sub>
- "Good" <sub>(2018-07-16, en, panda01a_msm8952_64)</sub>
- "Worked perfectly on my Asus ZenFone. Just one question: can i uninstall it or I'll have to fix it every time I install a new app?" <sub>(2018-06-20, pt, err_value)</sub>
- "It works fine for my Nexus 4 with rooted Android 5.1.1, good job!" <sub>(2018-06-14, en, mako)</sub>
- "It's really amazing how it works! Thanks a lot...... It solved my annoying problem!!" <sub>(2018-05-14, en, X1)</sub>
- "On Nexus 4 Android 5.1.1 LMY48T SuperSU 2.82 works great. Thank you!" <sub>(2018-04-10, cs, mako)</sub>
- "It works great thnks developer" <sub>(2018-03-13, en, GiONEE_WBW5617)</sub>
- "Thx fix my problem!!" <sub>(2018-03-05, en, ASUS_Z00VD)</sub>
- "Works very well. 10/10" <sub>(2018-03-03, en, GI528)</sub>
- "Worked like a charm. Amazing app." <sub>(2018-03-01, en, condor_umtsds)</sub>
- "Worked for me! Thanks! :D" <sub>(2017-12-22, en, ASUS_Z00VD)</sub>
- "Works 100℅ on Proline XM-502/android 5.1 Really great. Have turned off automatic updates. Thanks!" <sub>(2017-11-19, en, Proline_XM-502)</sub>
- "This app totally works👍" <sub>(2017-11-15, en, ASUS_X013D_1)</sub>
- "Worked on my rooted one plus x" <sub>(2017-11-03, en, OnePlus)</sub>
- "works" <sub>(2017-10-24, en, HWTIT-L6735)</sub>
- "Worked as described." <sub>(2017-10-15, en, elink8321_emmc)</sub>
- "Thanks for the least painful reboot in a while on my rooted Nexus 10!" <sub>(2017-10-07, en, manta)</sub>
- "Works well" <sub>(2017-09-17, en, H58)</sub>
- "Fixed my device from app optimization loop on every reboot which was soo annoying. Do I have to unfix on every system/user app upgrade??" <sub>(2017-09-17, en, Q450)</sub>
- "Oow is very nice" <sub>(2017-08-24, en, LS-4006)</sub>
- "Whoa working.." <sub>(2017-08-21, en, htc_v36bml_dugl)</sub>
- "whoaa warking....." <sub>(2017-08-20, en, i10)</sub>
- "Worked on my rooted phone" <sub>(2017-08-18, en, P6)</sub>
- "This software repaired my Android problem perfectly..thanks :)" <sub>(2017-08-17, en, A2010-a)</sub>
- "whoaa working....." <sub>(2017-08-14, en, Q352)</sub>
- "Working" <sub>(2017-08-12, en, ASUS_Z00SD)</sub>
- "Superb" <sub>(2017-08-08, en, htc_v36bml_dugl)</sub>
- "Worked great on my Moto e 1st Gen running Android 5.1." <sub>(2017-08-07, en, condor_umts)</sub>
- "It Woking" <sub>(2017-08-07, en, bd6735_35gu_v_l1)</sub>
- "Whoaa working...." <sub>(2017-08-05, en, era_4G)</sub>
- "Worked for me, Nexus 5. Thanks for your free tool." <sub>(2017-08-01, en, hammerhead)</sub>
- "Whoaa Working...." <sub>(2017-07-30, en, smart_speed)</sub>
- "Great! It worked for my P1S" <sub>(2017-07-24, es, prize6592_lwt_l)</sub>
- "Unfortunately got bootloop and I have philz recovery .how do I fix this ? 😅 Update: I install TWRP Recovery , Click mount and mount /system partition , opened advanced , Terminal wrote the cmd . and now my phone is up and running fine :) thank you very much" <sub>(2017-07-19, ar, HWMHA)</sub>
- "Works." <sub>(2017-07-15, en, mako)</sub>
- "It fixed my issue" <sub>(2017-07-03, en, mako)</sub>
- "Installed Clicked "Fix it" Rebooted 3 times just to be sure it is working. Works just fine for me." <sub>(2017-06-29, en, P6_lite)</sub>
- "Amazing app, it worked for me" <sub>(2017-06-29, en, Q345)</sub>
- "Worked on Moto E 1gen. Thanks!" <sub>(2017-06-28, pt, condor_udstv)</sub>
- "Fixed it completely. I use ZTE Nubia Z7 Max. Rarely only has to optimise 8 apps but it only takes 3 seconds." <sub>(2017-06-28, en, NX505J)</sub>
- "It's work for me....on MICROMAX Q413" <sub>(2017-06-15, en, Q413)</sub>
- "Worked on my Nexus 4. Just remember that if your apps receive an update, you must reapply the fix" <sub>(2017-06-11, en, addison)</sub>
- "Awesome" <sub>(2017-06-10, en, Q413)</sub>
- "Works perfectly Fixed "Android is upgrading" repeated issue on boot." <sub>(2017-05-29, en, P6)</sub>
- "This app worked really for me. Every power on, it was optimising all apps. Thank u...." <sub>(2017-05-25, en, Q380)</sub>
- "Worked for me! Android 5.1 with SuperSU rooting. Thanks!" <sub>(2017-05-07, en, P70-A)</sub>
- "Saved lot of time !" <sub>(2017-04-08, en, falcon_umtsds)</sub>

</details>

<details>
<summary>parted4Android (32)</summary>

- 🌟 <b>"Best alternative to AParted apps. Works and does what is supposed to do but the interface is not ao user friendly. Good partitioning and SD card repair tool. In my opinion it's the second best out there! Root required!"</b> <sub>(2021-12-11, en, HS7731ESP)</sub>
- 🌟 <b>"Las quejas aqui presentadas son por que la gente no lee la descripcion que dice "acerca de esta app" solo la descangan y sino les funciona ya ponen mala opinion. para que esta app funcione los requisitos de esta app aqui mencionados son - tener rooteado el telefono y actualizado el sistema binario del mismo -que "la tarjeta sd" este formateada o vacia. Oviamente no les funcionara sino cuentan con el telefono ya con permisos de super usuario o rooteado." — <i>“The complaints here are because people don't read the description; they just download it and give a bad review if it doesn't work. To use this app you need a rooted phone with updated binaries and a formatted or empty SD card. Obviously it won't work if your phone isn't rooted.”</i></b> <sub>(2020-09-29, es, HWWAS-H)</sub>
- 🌟 <b>"Worked perfectly using a custom ROM of marshmallow (lineage). Low scores for this app are from people who didn't read warnings and don't know what they're doing."</b> <sub>(2019-10-28, en, j3xnlte)</sub>
- 🌟 <b>"Honestly not sure why it has such low ratings. Always works a charm for me!"</b> <sub>(2018-08-16, en, HWATU-QG)</sub>
- 🌟 <b>"Super!!!Foi o único que conseguiu formatar o meu sd GPT em múltiplas partições e ainda montar todas!!! ps: você poderia colocar o formato ntfs/hpfs ?" — <i>“Super!!! It was the only one that managed to format my GPT SD card into multiple partitions and also mount all of them!!! P.S.: could you add the NTFS/HPFS format?”</i></b> <sub>(2017-03-29, pt, pocket23g)</sub>
- 🌟 <b>"The best app for recovery ext2 & ext4... Thanks.."</b> <sub>(2016-11-21, es, w5)</sub>
- "Niie najbolja ocijena ali nisam ni potišten." <sub>(2021-09-29, hr, vayu)</sub>
- "Mercci" <sub>(2021-09-22, fr, grandneove3g)</sub>
- "Exelente" <sub>(2021-06-29, es, grandpplte)</sub>
- "la app puede que sirva en otros dispositivos pero en el caso del j2 prime no se puede crear un ext2 por la razón que el dispositivo no reconoce dicha partición en fín buena app" <sub>(2021-02-15, es, grandpplte)</sub>
- "Supa gutt" <sub>(2021-01-18, de, gt510lte)</sub>
- "GOOD FOR IN THIS COVID 19 TIME" <sub>(2020-06-10, en, j2corelte)</sub>
- "my sd card isn't read on my device, i have big hope on this aplication" <sub>(2019-03-14, id, riva)</sub>
- "Excelente" <sub>(2018-07-31, es, PIXI4_5_4G)</sub>
- "Is great" <sub>(2018-06-16, en, j3popeltemtr)</sub>
- "sip gue berhasil memori gu nambah 16 gb" <sub>(2018-04-05, id, ASUS_X014D_1)</sub>
- "Ok" <sub>(2018-01-23, id, cross82_3821)</sub>
- "I can't find mount file or folder. Dats my fault. BT apps is nice. M sad , I can't use, coz mount folder cnt find." <sub>(2017-07-31, en, Primo HM2)</sub>
- "У меня SD карта не форматировалась, а данные сами восстанавливались, но эта прога помогла её восстановить" — <i>“My SD card wouldn't format, and the data kept restoring itself, but this program helped me fix it.”</i> <sub>(2017-06-10, ru, P731A20)</sub>
- "Wow" <sub>(2017-05-11, en, LS-4503)</sub>
- "Ok" <sub>(2017-04-22, ar, j1pop3g)</sub>
- "Look like goods" <sub>(2017-03-12, id, HWY541-U)</sub>
- "We need a more intuitive interface... But i like it..." <sub>(2016-11-12, es, w5)</sub>
- "Good — I Formatted My Sd Card Keep It up working goodly on honor 6" <sub>(2016-10-09, fi, P01Y)</sub>
- "Muy buena — Esta app me ha servido para eliminar las particiones de mi tarjeta sd, muchas gracias a los desarrolladores" — <i>“Very good. This app helped me remove the partitions on my SD card, thank you very much to the developers.”</i> <sub>(2016-09-19, es, b2lssn)</sub>
- "No Swap Portion ?" <sub>(2016-09-06, en, HWY520-U)</sub>
- "Worked really well to create partitions for Link2SD." <sub>(2016-07-26, en)</sub>
- "Cool — Thanks" <sub>(2016-07-18, ro, VF-895N)</sub>
- "PARTED4 FOR ANDROID — Baik,akan saya coba untu parted SD dengan android berakar.Semoga ini akan saya lakukan dapat berjalan baik dan tidak ada bug pada android 5.1." <sub>(2016-06-28, id, cross8735m_3350)</sub>
- "Rešio problem" <sub>(2016-05-16, sr, Arty_A3)</sub>
- "Good" <sub>(2016-05-11, en, SYMPHONY_W71i)</sub>
- "Works very well with KitKat! Can partition Samsung 32GB SD card easily!" <sub>(2016-04-15, en, condor_umtsds)</sub>

</details>

<details>
<summary>Eraser (4)</summary>

- 🌟 <b>"Boss..... boleh request ga? Tambahin dong bintangnya jadi 10 star, ntar gua tambahin 90 stars jadi 100 stars dah buat aplikasi ini good good good" — <i>“Boss..... can I make a request? Please add more stars so it goes up to 10 stars, then I'll add 90 more to make it 100 stars for this app. Good good good.”</i></b> <sub>(2017-05-08, id, baffinlite)</sub>
- 🌟 <b>"Le meilleur" — <i>“The best.”</i></b> <sub>(2017-01-03, fr, afyonlte)</sub>
- 🌟 <b>"Le meilleur des meilleurs.....pas la peine d'utiliser le pc je dis çà parce que j'avais partitionné mon SD card et après je voulais la récupérer en vain avec plusieurs application sur le pc et même sur android mais avec cette application j'ai pu récupérer le volume total de ma carte.....merci infiniment le développeur." — <i>“The best of the best..... no need to use a PC. I had partitioned my SD card and then tried in vain to recover it with several apps on the PC and even on Android, but with this app I got back the full capacity of my card..... thank you so much, developer.”</i></b> <sub>(2016-09-15, fr, serranolte)</sub>
- "Great app thank you for making" <sub>(2016-06-24, en, j1qltevzw)</sub>

</details>

<details>
<summary>Space Machine (4)</summary>

- 🌟 <b>"Very awesome!!!"</b> <sub>(2016-08-14, zh-Hant, D6603)</sub>
- "Great thing — I was succesfully on my other device android 4.4" <sub>(2016-08-21, id, Vandroid)</sub>
- "Sympa" <sub>(2016-07-29, fr, E6653)</sub>
- "Review from flexible space :) — I'm on flexible space with moto-e 1st gen. Kitkat" <sub>(2016-07-11, en, condor_umtsds)</sub>

</details>

<details>
<summary>Root Protector (4)</summary>

- 🌟 <b>"Works great — Had a problem on n but no worries on marshmallow. Works great on my Nexus 6 running cm13. Right on!"</b> <sub>(2016-06-05, en, shamu)</sub>
- "Good" <sub>(2018-01-21, id, ASUS_Z00RD_7)</sub>
- "Its really good" <sub>(2017-09-29, en, Pixi3-7_3G)</sub>
- "Por — Good" <sub>(2016-10-08, th, ASUS_Z00VD)</sub>

</details>

<details>
<summary>RAM Cleanup (1)</summary>

- 🌟 <b>"Simple app with straight results! — About as straight forward as a app can get."</b> <sub>(2016-06-05, en, shamu)</sub>

</details>

<details>
<summary>Link2Cloud (1)</summary>

- "Buena" — <i>“Good.”</i> <sub>(2017-04-20, es, herolte)</sub>

</details>

</details>

#### Skills

```
Filesystems    BTRFS, ext2/3/4, XFS, OneFS
Languages      C, Python, Rust, Go, Bash
Infra          Kubernetes (CKA), Docker, AWS, GCP, Ansible, Pulumi
Kernel         eBPF, xfstests, QEMU, KernelCI
```

#### Get in touch

- Blog: [giis.co.in](https://giis.co.in)
- Email: lakshmipathi.g@gmail.com
