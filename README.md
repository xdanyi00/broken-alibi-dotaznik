# Broken Alibi: stránka pro testery

Stránka se stažením testovací verze a dotazníkem. Stejný princip jako `pod-napetim-dotaznik`.

- **Hra ke stažení** patří do GitHub Releases jako příloha, ne do Gitu: `BrokenAlibi-<verze>.apk` a `BrokenAlibi-<verze>.exe`. Verzi mění konstanta `VERSION` v `index.html`, značka vydání je `v<verze>`.
- **Hra pro iPhone** je příloha stejného vydání, `BrokenAlibi-<verze>-web.zip`. Při každém nahrání do `main` ji `.github/workflows/pages.yml` rozbalí do složky `hra/` na webu. Do Gitu nepatří. Po výměně přílohy spusť úlohu Pages znovu.
- **Stažení je dočasně skryté**, ukáže se jen na adrese s `#tester` na konci. Odkaz dostane malá skupina testerů. Pro velkou betu se skrytí zase odstraní.
- **Stránka nic neodesílá.** V prohlížeči testera vznikne PDF a tester ho pošle na info@automatizacedanyi.com.
- Rozepsané odpovědi jsou jen v `localStorage` prohlížeče testera.
- PDF má odpovědi i jako JSON v metadatech Keywords, aby šly později sečíst.
- Otázky jsou schované za tlačítkem, protože prozrazují děj.
- **Nepatří sem řešení případu ani odkaz na zdrojový kód hry.**

## Soubory

- `index.html`: celá stránka, otázky jsou v poli `Q`
- `hero.jpg`, `og.jpg`: obrazovka hry a náhled odkazu
- `fonts/`: Source Serif 4 (SIL Open Font License)
- `vendor/`: pdfmake 0.3.16 (MIT) s písmem Roboto (Apache License 2.0)
